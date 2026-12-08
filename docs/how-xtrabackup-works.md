# How Percona XtraBackup works

Percona XtraBackup is based on InnoDB’s crash-recovery functionality.
It copies your InnoDB data files. The copied data is internally inconsistent.
Percona XtraBackup then performs crash recovery on the files to make them a
consistent, usable database again.

This works because InnoDB maintains a redo log, also called the transaction
log. The redo log contains a record of every change to InnoDB data. When InnoDB
starts, it inspects the data files and the transaction log. Then it performs two
steps:

1. Apply committed transaction log entries to the data files.

2. Roll back any transaction that modified data but did not commit.

## Backup phase

### Copy the data files and the redo log

Percona XtraBackup records the checkpoint log sequence number (LSN) when the backup starts. Then it copies the data files.
The copy takes time, and the files can change during the copy. Each file therefore reflects the database at a different point in time.

A background thread follows the redo log and copies every new entry. This thread runs for the entire backup.
The server writes the redo log in a circular way and reuses the files.

### Protect the redo log from reuse

The `--register-redo-log-consumer` option is disabled by default. When you enable this option, Percona XtraBackup registers as a redo log consumer at the start of the backup.

The server does not purge redo log entries that Percona XtraBackup has not copied. Percona XtraBackup reports the LSN it has copied, and the server uses this LSN to decide which entries it can purge.

If the server cannot reuse redo log space, DML statements wait until Percona XtraBackup copies the entries.

If the server removes redo log files before Percona XtraBackup copies them, the backup fails. To avoid this failure, enable `--register-redo-log-consumer` or configure redo log archiving with `--redo-log-arch-dir`.

### Backup locks

Percona XtraBackup uses [Backup locks :octicons-link-external-16:](https://docs.percona.com/percona-server/8.4/backup-locks.html) as a lightweight alternative to `FLUSH TABLES WITH READ LOCK` (FTWRL). The lock statement depends on the server:

* Percona Server for MySQL: `LOCK TABLES FOR BACKUP`

* MySQL: `LOCK INSTANCE FOR BACKUP`

The `--no-backup-locks` option disables backup locks and uses FTWRL instead.

Backup locks block DDL statements. Backup locks do not block DML statements that modify InnoDB tables.

!!! important

    The `BACKUP_ADMIN` privilege is required to query
    `performance_schema.log_status`. See [Privileges](privileges.md) for the full list of required privileges.

!!! admonition "See also"

    [MySQL Documentation: LOCK INSTANCE FOR BACKUP :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/lock-instance-for-backup.html)

The [`--lock-ddl`](xtrabackup-option-reference.md#lock-ddl) option controls when Percona XtraBackup takes the backup lock:

| Value | Behavior |
|-------|----------|
| `ON` (default) | Takes the lock at the beginning of the backup |
| `REDUCED` | Takes the lock after copying the `.ibd` files and before copying the non-InnoDB files |
| `OFF` | Does not take the lock |

### Copy the non-InnoDB files

Percona XtraBackup copies the non-InnoDB files while the backup lock is active.
The copied file types are `.MRG`, `.MYD`, `.MYI`, `.MAD`, `.MAI`, `.ARM`, `.ARZ`, `.CSM`, `.CSV`, `.opt`, and `.sdi`.

### Get the binary log coordinates

Percona XtraBackup avoids locks beyond the backup lock when the instance has only InnoDB tables. In this case, Percona XtraBackup reads the binary log coordinates from `performance_schema.log_status`.

The `--slave-info` option has an additional requirement:

* For Percona Server for MySQL, the `log_status` table includes the relay log coordinates. No extra lock is needed.

* For MySQL, Percona XtraBackup uses `FLUSH TABLES WITH READ LOCK` when `--slave-info` is set and replication does not use `SOURCE_AUTO_POSITION`.

After the files are copied, Percona XtraBackup completes these steps:

1. Run `FLUSH NO_WRITE_TO_BINLOG BINARY LOGS`.

2. Query `performance_schema.log_status` to get the LSN and the binary log coordinates.

3. Finish copying the redo log up to the LSN from the previous step.

4. Write the coordinates to `xtrabackup_binlog_info`. With `--slave-info`, also write `xtrabackup_slave_info`.

5. Release the locks.

Finally, Percona XtraBackup prints the binary log position to `STDERR` and exits with code 0 if all steps succeed.

Percona XtraBackup does not write `STDERR` to a file. Redirect the output to a file, for example, `xtrabackup OPTIONS 2> backupout.log`.

Percona XtraBackup also creates metadata files in the backup directory. See [Index of files created by Percona XtraBackup](xtrabackup-files.md).

## Prepare phase

This phase involves two primary operations: applying the redo log and the undo log.

### Redo log application (physical operation)

Percona XtraBackup directly applies changes recorded in the redo log to specific page offsets within the tablespace (`.ibd` file). This is a physical operation. The operation works at the page level, without regard for rows or transactions.

The redo log can contain uncommitted transactions, because the server can flush or write these transactions to the log. Therefore, the redo log application does not guarantee transactional consistency.

### Undo log application (logical operation)

After the redo log application, Percona XtraBackup uses the undo log to logically roll back changes from any uncommitted transactions present in the redo log.
Undo log records are of two types: `INSERT` and `UPDATE`. Each record contains a `table_id`, which Percona XtraBackup uses to locate the table definition.

To perform the rollback, Percona XtraBackup initializes the InnoDB engine and data dictionary. Then it uses Serialized Dictionary Information (SDI) from the tablespace to parse index pages and apply undo operations. SDI is a JSON representation of the table.

Percona XtraBackup loads tables as evictable and scans data dictionary indexes to relate `table_id` to tablespace. User tables are loaded only when needed for rollback. This design reduces memory and I/O usage and speeds up the `--prepare` phase.

### Consistency between InnoDB and MyISAM

The `--prepare` phase rolls InnoDB tables forward to the point where the backup completed. The phase does not roll them back to where the backup began.

This point matches the moment of the `log_status` query under the backup lock. When the backup uses FTWRL, the point matches the moment FTWRL was taken. As a result, the MyISAM data and the prepared InnoDB data are consistent with each other.

## Restore a backup

To restore a backup, use the `--copy-back` or `--move-back` option.

Percona XtraBackup reads these variables from `my.cnf` and checks that the directories exist:

* `datadir`

* `innodb_data_home_dir`

* `innodb_data_file_path`

* `innodb_log_group_home_dir`

* `innodb_undo_directory`

The `--copy-back` option copies the backup files to their target locations.
The general file copy skips the following files:

* Backup metadata files, for example `backup-my.cnf` and the `xtrabackup_*` files

* Compressed or encrypted files with the extensions `.qp`, `.lz4`, `.zst`, `.xbcrypt`, and `.pmap`

* Temporary files with the extension `.tmp`

Percona XtraBackup restores the redo log, undo tablespaces, and InnoDB system tablespace data files separately, to the directories set in the variables.

Percona XtraBackup preserves file attributes when it copies files. The files are owned by the user who created the backup. Change the file ownership to `mysql` before you start the database server.

The `--move-back` option is similar to `--copy-back`. The difference is that `--move-back` moves the files instead of copying them. This option removes the backup files, so use it with caution. Use `--move-back` when the disk does not have enough free space for both the data files and the backup copies.
