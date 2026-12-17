> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-xtrabackup/8.4/llms.txt).

# Create a full backup

## Command reference

Quick syntax for creating a full backup with common options:

```bash
xtrabackup --backup --target-dir=<path> [--user=<user>] [--password=<password>]
```

| Flag                    | Required | Description                                                                         |
| ----------------------- | -------- | ----------------------------------------------------------------------------------- |
| `--backup`              | Yes      | Runs xtrabackup in backup mode.                                                     |
| `--target-dir=<path>`   | Yes      | Directory where the backup is stored. Created if it does not exist.                 |
| `--user=<user>`         | No       | MySQL user for connecting to the server (default: current OS user).                 |
| `--password=<password>` | No       | Password for the MySQL user. Omit to be prompted, or use a login file for security. |

Example with authentication:

```bash
xtrabackup --backup --target-dir=/data/backups/ --user=backup --password=secret
```

______________________________________________________________________

To create a backup, run xtrabackup with the `--backup` option. You also must specify the `--target-dir` option, which is where the backup is stored. If the InnoDB data or log files are not stored in the same directory, you must specify their location. If the target directory does not exist, xtrabackup creates it. If the directory does exist and is empty, xtrabackup succeeds.

xtrabackup does not overwrite existing files. It will fail with operating system error 17, `file exists`.

To start the backup process, run *xtrabackup* as the `mysql` operating system user. See [Operating system user for xtrabackup](https://docs.percona.com/percona-xtrabackup/8.4/backup-os-user.md) for details. Use the following command:

```bash
xtrabackup --backup --target-dir=/data/backups/
```

This operation stores the backup at `/data/backups/`. If you specify a relative path, the target directory is relative to the current directory.

During the backup process, the output shows the copied data files, and a log file thread that scans and copies from the log files.

The following is an example of the output:

Expected output

```text
...
2026-10-13T17:14:12.911323-00:00 0 [Note] [MY-011825] [Xtrabackup] Executing FLUSH NO_WRITE_TO_BINLOG ENGINE LOGS...
2026-10-13T17:14:12.912983-00:00 0 [Note] [MY-011825] [Xtrabackup] The latest check point (for incremental): '36478353'
2026-10-13T17:14:12.912994-00:00 0 [Note] [MY-011825] [Xtrabackup] Stopping log copying thread at LSN 36479260
2026-10-13T17:14:12.916037-00:00 0 [Note] [MY-011825] [Xtrabackup] Executing UNLOCK TABLES
2026-10-13T17:14:12.916228-00:00 0 [Note] [MY-011825] [Xtrabackup] All tables unlocked
2026-10-13T17:14:12.917457-00:00 0 [Note] [MY-011825] [Xtrabackup] Backup created in directory '/data/backups/'
2026-10-13T17:14:12.917481-00:00 0 [Note] [MY-011825] [Xtrabackup] MySQL binlog position: filename 'binlog.000004', position '198', GTID of the last change '78cf2c47-c729-11f1-90e4-f23a559b785b:1-5'
2026-10-13T17:14:12.921613-00:00 0 [Note] [MY-011825] [Xtrabackup] Backup size: 98.59 MiB (103373868 bytes)
2026-10-13T17:14:13.924839-00:00 0 [Note] [MY-011825] [Xtrabackup] Transaction log of lsn (36478353) to (36479270) was copied.
2026-10-13T17:14:14.161363-00:00 0 [Note] [MY-011825] [Xtrabackup] completed OK!
```

The last line of the output is `completed OK!`. Also check the exit code of the command: `0` means that the backup succeeded, any other value means that it failed.

Note

Log copying thread checks the transactional log every second to see if there were any new log records written that need to be copied, but there is a chance that the log copying thread might not be able to keep up with the amount of writes that go to the transactional logs, and will hit an error when the log records are overwritten before they could be read.

After the backup is finished, the target directory will contain files such as the following, for a server with a `test` database that contains two InnoDB tables:

```shell
ls -lh /data/backups/
```

The result should look like this:

Expected output

```text
total 182M
drwx------  7 mysql mysql 4.0K Sep  6 10:19 .
drwxrwxrwt 11 mysql mysql 4.0K Sep  6 11:05 ..
-rw-r-----  1 mysql mysql  387 Sep  6 10:19 backup-my.cnf
-rw-r-----  1 mysql mysql  76M Sep  6 10:19 ibdata1
drwx------  2 mysql mysql 4.0K Sep  6 10:19 mysql
drwx------  2 mysql mysql 4.0K Sep  6 10:19 performance_schema
drwx------  2 mysql mysql 4.0K Sep  6 10:19 sbtest
drwx------  2 mysql mysql 4.0K Sep  6 10:19 test
drwx------  2 mysql mysql 4.0K Sep  6 10:19 world2
-rw-r-----  1 mysql mysql  116 Sep  6 10:19 xtrabackup_checkpoints
-rw-r-----  1 mysql mysql  433 Sep  6 10:19 xtrabackup_info
-rw-r-----  1 mysql mysql  106M Sep  6 10:19 xtrabackup_logfile
```

The backup can take a long time, depending on how large the database is. It is safe to cancel at any time, because xtrabackup does not modify the database.

## Next step

[Prepare the backup](https://docs.percona.com/percona-xtrabackup/8.4/prepare-full-backup.md)
