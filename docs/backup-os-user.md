# Operating system user for xtrabackup

Two different users take part when you run *xtrabackup*:

* The database user that *xtrabackup* uses to connect to the server

* The operating system user that runs the *xtrabackup* process and reads
and writes files on disk

See [Connection and privileges needed](privileges.md) for the database user.

On a package installation, the `mysql` system user owns the data directory and
the files in the directory. The default data directory is `/var/lib/mysql`.
Other users cannot read these files. Run *xtrabackup* as the `mysql` user.
The `mysql` user already has the required access. The backup files that
*xtrabackup* writes belong to `mysql`. The server starts without an ownership
change after `mysql` restores a backup.

You do not need the `root` user to create, prepare, or restore a backup.
Use `root` or `sudo` only for system operations. These operations install
packages, create the backup directory, and stop and start the server.

## Create the backup directory

The examples store backups in `/data/backups`. *xtrabackup* creates the
directory of each backup, such as `/data/backups/full`. *xtrabackup* does not
create `/data/backups`. The `mysql` user must be able to write to
`/data/backups`.

The user that runs *xtrabackup* owns the backup files. Here, this user is
`mysql`. Create `/data/backups` with `mysql` as the owner:

```shell
sudo install -d -o mysql -g mysql -m 0750 /data/backups
```

If `root` created the directory, the `mysql` user cannot write to the
directory. The backup then fails with `cannot mkdir: 13 /data/backups/full/`.
Change the ownership of the directory to `mysql`:

```shell
sudo chown mysql:mysql /data/backups
```

If you cannot change the ownership of the backup directory, you can run
*xtrabackup* as `root`. This choice is not recommended. The backup files then
belong to `root`. See [Do not run as root](#do-not-run-as-root). The operator
is responsible for this choice.

## Switch to the mysql user

The `mysql` user has no password and no login shell. Open one shell as `mysql`.
Run the *xtrabackup* commands of this documentation in that shell:

```shell
sudo -u mysql bash
```

The following commands take a backup, prepare the backup, and leave the shell:

```shell
xtrabackup --backup --target-dir=/data/backups/full
xtrabackup --prepare --target-dir=/data/backups/full
exit
```

To run a single command as `mysql` without a shell, add `sudo -u mysql` before
the command:

```shell
sudo -u mysql xtrabackup --backup --target-dir=/data/backups/full
```

On a system without `sudo`, the `root` user can do the same with `runuser`:

```shell
runuser -u mysql -- xtrabackup --backup --target-dir=/data/backups/full
```

## Database user

If you do not give the `--user` option, *xtrabackup* connects as the database
user with the name of the operating system user. Here, this name is `mysql`.

Name the database user with `--user` and `--password`. See
[Connection and privileges needed](privileges.md). You can also create a
database user named `mysql`. This database user authenticates through the
local socket and has the privileges for a full backup. When the `mysql`
operating system user runs *xtrabackup*, the connection needs no password.

The connection uses the local socket. Set the `--socket` option if the server
socket is not in the default location.

Socket authentication needs the `auth_socket` plugin. Check whether the plugin
is active:

```sql
SELECT PLUGIN_STATUS FROM INFORMATION_SCHEMA.PLUGINS WHERE PLUGIN_NAME = 'auth_socket';
```

If the query returns no row, install the plugin:

```sql
INSTALL PLUGIN auth_socket SONAME 'auth_socket.so';
```

Run the following statements to create the database user with the
privileges for a full backup:

```sql
CREATE USER 'mysql'@'localhost' IDENTIFIED WITH auth_socket;
GRANT BACKUP_ADMIN, PROCESS, RELOAD, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'mysql'@'localhost';
GRANT SELECT ON performance_schema.log_status TO 'mysql'@'localhost';
GRANT SELECT ON performance_schema.keyring_component_status TO 'mysql'@'localhost';
GRANT SELECT ON performance_schema.replication_group_members TO 'mysql'@'localhost';
```

## Scheduled backups

A `cron` job runs *xtrabackup* as `mysql` when you set the user field in an
`/etc/cron.d` entry:

```text
30 1 * * * mysql xtrabackup --backup --target-dir=/data/backups/$(date +\%F)
```

A `systemd` service runs *xtrabackup* as `mysql` with `User=mysql`:

```ini
[Service]
User=mysql
Group=mysql
ExecStart=/usr/bin/xtrabackup --backup --target-dir=/data/backups/full
```

## Run xtrabackup as a dedicated user

If you prefer not to use the `mysql` user, create a dedicated system user.
Assign `mysql` as the primary group of this user. This group gives read access
to the server's files. The example creates the user `xtrabackup`. The
dedicated user owns `/data/backups`. The `mysql` group can read
`/data/backups`. The `mysql` user can then read a backup during a restore:

```shell
sudo useradd --system --no-create-home --shell /usr/sbin/nologin --gid mysql xtrabackup
sudo install -d -o xtrabackup -g mysql -m 0750 /data/backups
```

Unless you give `--user`, the dedicated user connects as the database user
`xtrabackup`. Create this database user as described in
[Database user](#database-user).

Take and prepare the backup as the dedicated user:

```shell
sudo -u xtrabackup xtrabackup --backup --target-dir=/data/backups/full
sudo -u xtrabackup xtrabackup --prepare --target-dir=/data/backups/full
```

The data directory must allow access for the `mysql` group. The packages
create the directory with mode `0750`. This mode is enough. If you restrict
the mode to `0700`, the backup fails with
`Can't change dir to '/var/lib/mysql' (OS errno 13 - Permission denied)`.
Set the mode back to `0750`:

```shell
sudo chmod 0750 /var/lib/mysql
```

A dedicated user cannot write into the data directory. Restore the backup as
the `mysql` user, not as the dedicated user:

```shell
sudo -u mysql xtrabackup --copy-back --target-dir=/data/backups/full
```

## Do not run as root

If you run *xtrabackup* as `root`, `root` owns the backup files. The `mysql`
user cannot read these files. The restore then must run as `root`. You must
change the ownership of the restored files back to `mysql` before the server
starts. Run *xtrabackup* as `mysql` to avoid these steps.

!!! warning "Existing backups owned by root"

    A backup taken as `root` has files that `root` owns. The `mysql` user
    cannot read these files. A restore of this backup requires `root`. Run the
    restore as `root`, and then change the ownership of the data directory.
    You can also change the ownership of the backup to `mysql`. Then restore
    the backup as `mysql`:

    ```shell
    sudo chown -R mysql:mysql /data/backups/full
    sudo -u mysql xtrabackup --copy-back --target-dir=/data/backups/full
    ```

    Take backups as `mysql`. These backups need no ownership change.

## When the server runs as the root user

The server refuses to run as the `root` operating system user unless you start
the server with `--user=root`. The default is not `--user=root`. In the rare
case where you deliberately run the server as `root`, `root` owns the data
directory. The `mysql` user cannot read the data directory. Then *xtrabackup*
must also run as `root`.

This is the only case where *xtrabackup* runs as `root`. `root` then owns the
backup files. The restore also runs as `root`. The operator is responsible for
the security of that setup.

!!! admonition "See also"

    [Connection and privileges needed](privileges.md)

    [Restore a backup](restore-a-backup.md)

    [Work with SELinux](work-with-selinux.md)
