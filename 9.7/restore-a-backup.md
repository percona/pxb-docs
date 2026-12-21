> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-xtrabackup/9.7/llms.txt).

# Restore full, incremental, and compressed backups

## Command reference

Quick syntax for restoring a prepared backup:

```bash
xtrabackup --copy-back --target-dir=<path> [--datadir=<path>]
```

Or to move files instead of copying (backup directory will be emptied):

```bash
xtrabackup --move-back --target-dir=<path> [--datadir=<path>]
```

| Flag                  | Required | Description                                                                                                            |
| --------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------- |
| `--copy-back`         | Yes\*    | Copies backup files from the backup directory to the datadir. Preserves the original backup.                           |
| `--move-back`         | Yes\*    | Moves backup files to the datadir. Removes files from the backup directory. Use one of `--copy-back` or `--move-back`. |
| `--target-dir=<path>` | Yes      | Directory containing the prepared backup to restore.                                                                   |
| `--datadir=<path>`    | No       | Destination directory for restored files. Defaults to the server datadir (for example, from `my.cnf`).                 |

Example (copy back to default datadir):

```bash
xtrabackup --copy-back --target-dir=/data/backups/
```

Example (copy back to a specific datadir):

```bash
xtrabackup --copy-back --target-dir=/data/backups/ --datadir=/var/lib/mysql
```

Warning

Backup needs to be prepared before it can be restored.

The restore backup procedure is the same for full, incremental, and compressed backups.

The restore has two kinds of steps. An administrator stops and starts the server with `sudo`. These steps are system operations. The `mysql` operating system user copies the files back. This user owns the server’s files. The restored files then belong to `mysql`. The server can read these files. See [Operating system user for xtrabackup](https://docs.percona.com/percona-xtrabackup/9.7/backup-os-user.md) to switch to the `mysql` user.

1. As an administrator, stop the server. The service is named `mysql` on Debian and Ubuntu. The service is named `mysqld` on Red Hat Enterprise Linux and derivatives:

   ```bash
   sudo systemctl stop mysql
   ```

1. As the `mysql` user, empty the data directory. Copy the backup to the data directory with the `--copy-back` option:

   ```bash
   find /var/lib/mysql -mindepth 1 -delete
   xtrabackup --copy-back --target-dir=/data/backups/
   ```

1. As an administrator, start the server:

   ```bash
   sudo systemctl start mysql
   ```

If you don’t want to save your backup, you can use the `--move-back` option which will move the backed up data to the datadir.

If you don’t want to use `--copy-back` and `--move-back` options, you can also use rsync or cp to restore the files.

Note

The datadir must be empty before restoring the backup. Also, it’s important to note that MySQL server needs to be shut down before restore is performed. You cannot restore to a datadir of a running mysqld instance (except when importing a partial backup).

An example of the **rsync** command to restore the backup, run as the `mysql` user:

```shell
rsync -avrP /data/backup/ /var/lib/mysql/
```

### Restored files owned by another user

When the restore runs as `mysql`, the restored files belong to `mysql`. The server starts without a change of ownership. If you took or restored a backup as `root`, `root` owns the files. The server runs as `mysql` and cannot read these files. As an administrator, change the ownership to `mysql` before you start the server:

```bash
sudo chown -R mysql:mysql /var/lib/mysql
```

### Restore under SELinux

With `--copy-back`, *xtrabackup* creates the restored files inside the data directory. The files take the SELinux label of the data directory. You need no extra step. With `--move-back` on the same filesystem as the data directory, the files keep the label of the backup location. The server then fails to start with a `Permission denied` error in the server log. This failure occurs although the ownership is correct. Reset the label after a `--move-back`:

```bash
sudo restorecon -Rv /var/lib/mysql
```

If you restore into a data directory outside the default `/var/lib/mysql`, define its SELinux label first. See [Work with SELinux](https://docs.percona.com/percona-xtrabackup/9.7/work-with-selinux.md).

## Prepare grastate.dat for Galera cluster (Optional)

When restoring a backup of a Percona XtraDB Cluster, be sure the `grastate.dat` file is present and correctly populated before you start the node. The example demonstrates how to restore a backup on a single node and then bootstrap a new Percona XtraDB Cluster. Once the first node is up, additional nodes can join later via IST (Incremental State Transfer) or SST (State Snapshot Transfer).

This `grastate.dat` file contains the following information:

- `UUID` - identifies the specific Galera cluster the node last belonged to.
- `seqno` - indicates the global transaction number of the last committed write-set on that node.
- `safe_to_bootstrap` flag - indicates whether the node was the last to shut down gracefully. A value of `1` means the node was the last to shut down gracefully and it is safe to use this node to bootstrap a new cluster. A value of `0` means the node was not the last to shut down gracefully and it should not be used to start the cluster.

After preparing and restoring the backup, do the following steps:

1. Extract the Galera state information from the backup metadata file located in the restored datadir (for example, `/var/lib/mysql`). The extracted information is represented in the `uuid:seqno` format.

   ```bash
   cat /var/lib/mysql/xtrabackup_galera_info
   ```

   Expected output

   ```text
   3f9d1c8e-4a12-11ee-bc3c-8c8590c4abcd:145672
   ```

1. Create or update the `grastate.dat` file in the datadir using the extracted `UUID` and `seqno`. In this example, the node is used to bootstrap a new cluster, so `safe_to_bootstrap` is set to `1`.

   Note

   Set `safe_to_bootstrap` to `1` only on the node that will be used to bootstrap a new cluster. All other nodes must have `safe_to_bootstrap` set to `0`.

   Bootstrap node (`safe_to_bootstrap: 1`):

   ```bash
   cat > /var/lib/mysql/grastate.dat <<EOF
   # GALERA saved state
   version: 2.1
   uuid: 3f9d1c8e-4a12-11ee-bc3c-8c8590c4abcd
   seqno: 145672
   safe_to_bootstrap: 1
   EOF
   ```

   All other nodes (`safe_to_bootstrap: 0`):

   ```bash
   cat > /var/lib/mysql/grastate.dat <<EOF
   # GALERA saved state
   version: 2.1
   uuid: 3f9d1c8e-4a12-11ee-bc3c-8c8590c4abcd
   seqno: 145672
   safe_to_bootstrap: 0
   EOF
   ```

1. Ensure the file has the correct ownership:

   ```shell
   chown mysql:mysql /var/lib/mysql/grastate.dat
   ```

If `grastate.dat` is missing or contains incorrect values, the node may fail to start or attempt an unsafe cluster bootstrap.

Data is now restored, and you can start the server.
