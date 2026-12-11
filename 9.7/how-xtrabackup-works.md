> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-xtrabackup/9.7/llms.txt).

# How Percona XtraBackup works

Percona XtraBackup is based on InnoDB crash recovery. It copies the InnoDB data files while the server keeps running. The copied files are not consistent with each other. Percona XtraBackup then runs crash recovery on the copy. This step makes the copy a consistent, usable database.

InnoDB keeps two logs in separate files:

- The redo log is in the `#innodb_redo` directory. This log records every change to InnoDB pages.
- The undo log is in the undo tablespaces. This log keeps the previous version of each row that a transaction changes. InnoDB uses these versions to roll back a transaction.

Crash recovery uses both logs in two steps:

1. Apply the redo log to the InnoDB data files. The redo log also contains changes from transactions that did not commit. After this step, those changes are in the pages.
1. Roll back the transactions that did not commit. This step uses the undo log.

## The three steps

A backup and restore has three steps:

| Step      | Result                               | Procedure                                                                                       |
| --------- | ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Backup    | Copies the files and the redo log    | [Create a full backup](https://docs.percona.com/percona-xtrabackup/9.7/create-full-backup.md)   |
| Prepare   | Makes the copy consistent            | [Prepare a full backup](https://docs.percona.com/percona-xtrabackup/9.7/prepare-full-backup.md) |
| Copy-back | Puts the files in the data directory | [Restore a backup](https://docs.percona.com/percona-xtrabackup/9.7/restore-a-backup.md)         |

The following sections describe each step.

## How a full backup works

The server keeps running and accepting writes during a backup. Percona XtraBackup does not stop InnoDB writes. The tool copies the InnoDB data files as they are. At the same time, it copies the redo log. The redo log contains every change made while the files are copied. The prepare step uses these changes to bring all pages to the same point in time.

A full backup has the following stages.

### Block DDL changes

Percona XtraBackup takes a [backup lock](https://docs.percona.com/percona-server/8.4/backup-locks.html) . The lock statement depends on the server:

- Percona Server for MySQL uses `LOCK TABLES FOR BACKUP`.
- MySQL uses `LOCK INSTANCE FOR BACKUP`.

A backup lock is a lightweight alternative to `FLUSH TABLES WITH READ LOCK` (FTWRL).

The lock blocks data definition language (DDL) statements such as `CREATE`, `ALTER`, `DROP`, `RENAME`, and `TRUNCATE`. Table files cannot change while Percona XtraBackup copies them. Inserts, updates, and deletes continue.

Important

The `BACKUP_ADMIN` privilege is required. See [Privileges](https://docs.percona.com/percona-xtrabackup/9.7/privileges.md) for the full list.

See also

[MySQL Documentation: LOCK INSTANCE FOR BACKUP](https://dev.mysql.com/doc/refman/9.7/en/lock-instance-for-backup.html)

The [`--lock-ddl`](https://docs.percona.com/percona-xtrabackup/9.7/xtrabackup-option-reference.md#lock-ddl) option controls when Percona XtraBackup takes the backup lock:

| Value          | Behavior                                                                                                                                           |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ON` (default) | Takes the lock at the start of the backup and holds it until the end                                                                               |
| `REDUCED`      | Takes the lock after copying the `.ibd` files and before copying the non-InnoDB files                                                              |
| `OFF`          | Not recommended. Does not take the lock at the start. If the server has MyISAM or RocksDB tables, takes a lock before copying the non-InnoDB files |

The `--no-backup-locks` option turns off backup locks and sets `--lock-ddl=OFF`. Percona XtraBackup then uses FTWRL when it needs a lock.

Warning

Do not use `--lock-ddl=OFF` or `--no-backup-locks`. Without the backup lock, DDL statements can run while Percona XtraBackup copies files. The backup can then be inconsistent. The prepare step or the restore can fail.

With `--lock-ddl=REDUCED`, DDL statements can run during most of the backup. See [Reduced backup lock time](https://docs.percona.com/percona-xtrabackup/9.7/reduction-in-locks.md).

### Copy the redo log

Percona XtraBackup records the checkpoint log sequence number (LSN) when the backup starts. The checkpoint LSN is the point in the redo log from which crash recovery starts.

The tool reads the redo log from this point and writes it to `xtrabackup_logfile` in the backup directory. A background thread then keeps copying new redo log entries until the end of the backup. By default, the thread copies every second.

The server reuses redo log space when it no longer needs the space. If the server overwrites entries before Percona XtraBackup copies them, the backup fails. To avoid this failure, use one of the following options:

- `--register-redo-log-consumer`: Percona XtraBackup registers as a redo log consumer. The server keeps redo log entries until Percona XtraBackup copies them. This option is disabled by default. If Percona XtraBackup copies slower than the server writes, DML statements can wait.
- `--redo-log-arch-dir`: Sets the redo log archive directory when the server does not set one. The server archives redo log files, and Percona XtraBackup reads the archive.

### Copy the InnoDB files

Percona XtraBackup copies the system tablespace (`ibdata1`), the undo tablespaces, and every `.ibd` file. The `--parallel` option sets the number of copy threads. The default is one thread.

The server keeps changing pages while Percona XtraBackup copies them. A copied page can miss a recent change. The change is then only in the redo log. This behavior is expected. The prepare step applies the redo log to fix these pages.

### Copy the non-InnoDB files

MyISAM, CSV, Archive, and Merge tables do not use the redo log. These tables must not change while Percona XtraBackup copies them.

- On Percona Server for MySQL, `LOCK TABLES FOR BACKUP` blocks writes to these tables.
- On MySQL, `LOCK INSTANCE FOR BACKUP` does not block writes to these tables. If the server has MyISAM tables, Percona XtraBackup uses FTWRL. FTWRL blocks all writes, including InnoDB writes, until the end of the backup.

Percona XtraBackup copies files with the following extensions: `.MRG`, `.MYD`, `.MYI`, `.MAD`, `.MAI`, `.ARM`, `.ARZ`, `.CSM`, `.CSV`, `.opt`, and `.sdi`.

### Get the consistency point

Percona XtraBackup runs `FLUSH NO_WRITE_TO_BINLOG BINARY LOGS`. Then it reads `performance_schema.log_status`. The server returns one consistent snapshot of the following values:

- The binary log file and position
- The executed global transaction identifier (GTID) set
- The InnoDB LSN and checkpoint LSN
- The position of each replication channel

The backup represents the database at this moment. Percona XtraBackup writes the following files:

- `xtrabackup_binlog_info` contains the binary log file and position. It also contains the GTID set when `gtid_mode` is `ON`.
- `xtrabackup_slave_info` contains the source coordinates of a replica. Percona XtraBackup creates this file with the `--slave-info` option.

The `--slave-info` option can need an extra lock:

- On Percona Server for MySQL, `log_status` includes the relay log coordinates. No extra lock is needed.
- On MySQL, Percona XtraBackup uses FTWRL when replication does not use `SOURCE_AUTO_POSITION`.

### Finish the backup

The background thread copies the redo log up to the LSN from `log_status` and stops. Percona XtraBackup then completes these steps:

1. Release the locks.
1. Copy the buffer pool dump file, if the file exists.
1. Write `xtrabackup_checkpoints`, `backup-my.cnf`, and `xtrabackup_info`.

The `xtrabackup_checkpoints` file contains the backup type, `from_lsn`, `to_lsn`, and `last_lsn`. For a full backup, `backup_type` is `full-backuped` and `from_lsn` is `0`.

The `backup-my.cnf` file contains the InnoDB settings of the source server. The prepare step reads this file.

For the complete list of files, see [Index of files created by Percona XtraBackup](https://docs.percona.com/percona-xtrabackup/9.7/xtrabackup-files.md).

Percona XtraBackup prints the binary log position to `STDERR`. The tool exits with code 0 if all steps succeed.

Percona XtraBackup does not write `STDERR` to a file. Redirect the output to a file, for example `xtrabackup OPTIONS 2> backupout.log`.

## How prepare works

The copied files are not usable yet. The pages come from different moments, and the changes made during the copy are in `xtrabackup_logfile`. The prepare step runs InnoDB crash recovery on the backup directory. The server is not involved. Percona XtraBackup includes InnoDB and runs the recovery itself.

The prepare step does the following:

1. Applies the redo log from `xtrabackup_logfile`. Every page then reaches the point where the backup finished.
1. Applies the undo log. This step rolls back the transactions that were still running at that point. The undo log is in the undo tablespaces in the backup directory.

The prepare step does not read the `my.cnf` of the server. It reads the InnoDB settings from `backup-my.cnf` in the backup directory.

To roll back transactions, InnoDB needs the table definitions. Percona XtraBackup reads them from the Serialized Dictionary Information (SDI) stored in the `.ibd` files.

The `--use-memory` option sets the memory for the prepare step. The default is 100 MB. A larger value reduces the number of page reads. See [Smart memory estimation](https://docs.percona.com/percona-xtrabackup/9.7/smart-memory-estimation.md) for the `--use-free-memory-pct` option.

When the prepare step finishes, `xtrabackup_checkpoints` shows `backup_type = full-prepared`. You can restore this backup.

The prepare step also creates `xtrabackup_galera_info` when the recovered InnoDB state has a Galera position. The file contains the position as `uuid:seqno`. The prepare step does not replace an existing file, except when it prepares an incremental backup.

The `--apply-redo-only` option stops after the redo log step and skips the rollback. Use this option only when you apply incremental backups. Before 9.7.2-2, use `--apply-log-only`. As of 9.7.2-2, use `--apply-redo-only`. Percona XtraBackup still accepts `--apply-log-only` and prints a deprecation warning.

### Consistency between InnoDB and MyISAM

The prepare step rolls InnoDB tables forward to the point where the backup completed. The step does not roll them back to the point where the backup began.

Percona XtraBackup stops copying the redo log at the LSN from the `log_status` query. While that query runs, writes to MyISAM tables are blocked. On Percona Server for MySQL, `LOCK TABLES FOR BACKUP` blocks the writes. On MySQL, FTWRL blocks the writes. As a result, the MyISAM data and the prepared InnoDB data are consistent with each other.

The backup point is always the `log_status` LSN, also with FTWRL. The lock only keeps the MyISAM tables unchanged while the query runs.

## How an incremental backup works

Every InnoDB page records the LSN of its last change. An incremental backup copies only the pages that changed after an earlier backup. Percona XtraBackup finds these pages by comparing the LSNs. The earlier backup can be a full backup or another incremental backup.

Everything else works as in a full backup. For each InnoDB file, the incremental backup has two files:

- A `.delta` file with the changed pages
- A `.meta` file with information about the tablespace, so that the prepare step can create a table that is new since the earlier backup

Percona XtraBackup copies non-InnoDB files in full. The incremental backup also has its own copy of the redo log written during the backup.

The `--backup-incremental-base` option sets the earlier backup. Before 9.7.2-2, use `--incremental-basedir`. As of 9.7.2-2, use `--backup-incremental-base`. Both names work the same way. A future release will remove `--incremental-basedir`.

With `--page-tracking`, the server keeps a list of changed pages. Percona XtraBackup does not have to read every page. See [Take an incremental backup using page tracking](https://docs.percona.com/percona-xtrabackup/9.7/page-tracking.md).

For the commands, see [Create an incremental backup](https://docs.percona.com/percona-xtrabackup/9.7/create-incremental-backup.md).

## How an incremental backup is prepared

Apply the incremental backups to the full backup one by one, in the order that you took them. The full backup directory becomes the backup that you restore.

Roll back uncommitted transactions only once, at the end. A transaction that is open in one backup can commit in the next one. An earlier rollback would remove its changes.

Without the final rollback: : Prepare the full backup and every incremental backup except the last one with `--apply-redo-only`. For each incremental backup, Percona XtraBackup first checks that the backup continues where the previous backup ended. If a backup is missing or the order is wrong, the prepare step stops with an error. Then Percona XtraBackup copies the changed pages from the `.delta` files into the full backup. It applies the redo log of the incremental backup. It does not roll back.

With the final rollback: : Prepare the last incremental backup without `--apply-redo-only`. Percona XtraBackup does the same steps and then rolls back the transactions that did not commit, as in [How prepare works](#how-prepare-works). The full backup is ready to restore. You do not need the incremental backup directories.

Before 9.7.2-2, use `--apply-log-only` instead of `--apply-redo-only`.

For the commands, see [Prepare an incremental backup](https://docs.percona.com/percona-xtrabackup/9.7/prepare-incremental-backup.md).

## How copy-back works

The `--copy-back` option copies a prepared backup into the data directory of the server. The `--move-back` option moves the files instead. Stop the server before you restore. The data directory must be empty unless you use `--force-non-empty-directories`.

Percona XtraBackup reads these variables from the configuration file:

- `datadir`
- `innodb_data_home_dir`
- `innodb_data_file_path`
- `innodb_log_group_home_dir`
- `innodb_undo_directory`

The tool copies the files in this order:

1. Undo tablespaces
1. The `#innodb_redo` directory is created
1. System tablespace
1. Binary log and binary log index file
1. All other files, in parallel with `--parallel` threads

The tool does not copy the following files:

- Backup metadata files, for example `backup-my.cnf`, `xtrabackup_logfile`, `xtrabackup_checkpoints`, `xtrabackup_binlog_info`, and `xtrabackup_tablespaces`
- Compressed or encrypted files with the extensions `.qp`, `.lz4`, `.zst`, `.xbcrypt`, and `.pmap`. Run `--decompress` or `--decrypt` first.
- Temporary files with the extension `.tmp`

The copied files belong to the user who ran Percona XtraBackup. Change the owner to `mysql` before you start the server.

The `--move-back` option removes the backup files. Use this option with caution. It is useful when the disk does not have enough space for both the data files and the backup copy.
