# Operating system user for running xtrabackup

When you run *xtrabackup*, two different users are involved (see
[Connection and privileges needed](privileges.md)):

* the **database user** that *xtrabackup* uses to connect to the server,

* the **operating system user** that runs the *xtrabackup* process and reads
and writes files on disk.

This page is about the operating system user. On a server installed from the
Percona packages, the data directory (`/var/lib/mysql` by default) and the
files in it are owned by the `mysql` system user and are not readable by
other users. Run *xtrabackup* as that `mysql` user: it already has the
required access, the backup files it writes are owned by `mysql`, and a backup
restored by `mysql` needs no change of ownership before the server starts.

You do not need the `root` user to back up, prepare or restore. `root` or
`sudo` is only needed for system operations: installing packages, creating
the backup directory, and stopping and starting the server.

## Create the backup directory

`/data/backups` is the directory where the backups are stored in the
examples. *xtrabackup* creates the directory of each backup, such as
`/data/backups/full`, but it does not create `/data/backups`, and the `mysql`
user must be able to write to it. Create it once for the `mysql` user. The
backup files are owned by the user that runs *xtrabackup*, which is `mysql`:

```shell
sudo install -d -o mysql -g mysql -m 0750 /data/backups
```

If the directory was created as `root`, the `mysql` user cannot write to it
and the backup fails with `cannot mkdir: 13 /data/backups/full/`. Change the
ownership of the directory to `mysql`:

```shell
sudo chown mysql:mysql /data/backups
```

If the ownership of the backup directory cannot be changed, running
*xtrabackup* as `root` works, but it is not recommended: the backup files are
then owned by `root` (see [Do not run as root](#do-not-run-as-root)), and
running the tool as `root` is the operator's responsibility.

## Switch to the mysql user

The `mysql` user has no password and no login shell. Open a shell as `mysql`
once, and run the *xtrabackup* commands of this documentation in that shell:

```shell
sudo -u mysql bash
```

For example, to take a backup, prepare it, and leave the shell:

```shell
xtrabackup --backup --target-dir=/data/backups/full
xtrabackup --prepare --target-dir=/data/backups/full
exit
```

To run a single command as `mysql` without opening a shell, put
`sudo -u mysql` in front of it:

```shell
sudo -u mysql xtrabackup --backup --target-dir=/data/backups/full
```

On a system without `sudo`, the `root` user can do the same with `runuser`:

```shell
runuser -u mysql -- xtrabackup --backup --target-dir=/data/backups/full
```

## Database user

If you do not give the `--user` option, *xtrabackup* connects as the database
user that has the name of the operating system user, which is `mysql` here.
Either name the database user with `--user` and `--password`, as described in
[Connection and privileges needed](privileges.md), or create a database user
named `mysql` that is authenticated through the local socket and has the
privileges needed for a backup. *xtrabackup* run by the `mysql` operating
system user then connects without a password.

Socket authentication needs the `auth_socket` plugin. Check whether it is
active, and install it if the query returns no row:

```sql
SELECT PLUGIN_STATUS FROM INFORMATION_SCHEMA.PLUGINS WHERE PLUGIN_NAME = 'auth_socket';
INSTALL PLUGIN auth_socket SONAME 'auth_socket.so';
```

Create the database user and grant it the backup privileges:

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

A `systemd` service runs it as `mysql` with `User=mysql`:

```ini
[Service]
User=mysql
Group=mysql
ExecStart=/usr/bin/xtrabackup --backup --target-dir=/data/backups/full
```

## Run xtrabackup as a dedicated user

If you prefer not to use the `mysql` user, create a dedicated system user and
give it read access to the server's files by making `mysql` its primary group.
The example creates the user `xtrabackup`. `/data/backups` is again the
directory where the backups are stored: here it is owned by the dedicated
user and readable by the `mysql` group, so that the `mysql` user can read a
backup when restoring it:

```shell
sudo useradd --system --no-create-home --shell /usr/sbin/nologin --gid mysql xtrabackup
sudo install -d -o xtrabackup -g mysql -m 0750 /data/backups
```

The dedicated user connects as the database user with its own name,
`xtrabackup`, unless you give `--user`. Create that database user in the same
way as described in [Database user](#database-user).

Take and prepare the backup as the dedicated user:

```shell
sudo -u xtrabackup xtrabackup --backup --target-dir=/data/backups/full
sudo -u xtrabackup xtrabackup --prepare --target-dir=/data/backups/full
```

The data directory must let the `mysql` group in. The packages create it with
mode `0750`, which is enough. If it has been tightened to `0700`, the backup
fails with `Can't change dir to '/var/lib/mysql' (OS errno 13 - Permission
denied)`; set it back to `0750`:

```shell
sudo chmod 0750 /var/lib/mysql
```

A dedicated user cannot write into the data directory. Restore the backup as
the `mysql` user, not as the dedicated user:

```shell
sudo -u mysql xtrabackup --copy-back --target-dir=/data/backups/full
```

## Do not run as root

Running *xtrabackup* as `root` makes the backup files owned by `root`, which
the `mysql` user cannot read, so the restore then also has to run as `root`
and the restored files have to be changed back to `mysql` ownership before
the server starts. Running as `mysql` avoids all of this.

!!! warning "Existing backups owned by root"

    A backup taken as `root` has files owned by `root`, which the `mysql` user
    cannot read. Restoring it requires `root`: either run the restore as
    `root` and change the ownership of the data directory afterwards, or
    change the ownership of the backup to `mysql` once and then restore it as
    `mysql`:

    ```shell
    sudo chown -R mysql:mysql /data/backups/full
    sudo -u mysql xtrabackup --copy-back --target-dir=/data/backups/full
    ```

    Take new backups as `mysql` so that they do not need this.

## When the server runs as the root user

The server refuses to run as the `root` operating system user unless it is
started with `--user=root`, and this is not the default. In the rare case
where the server is deliberately run as `root`, its data directory is owned by
`root` and the `mysql` user cannot read it, so *xtrabackup* must be run as
`root` as well. This is the only case where *xtrabackup* is run as `root`. The
backup files are then owned by `root`, the restore is also run as `root`, and
securing that setup is the operator's responsibility.

!!! admonition "See also"

    [Connection and privileges needed](privileges.md)

    [Restore a backup](restore-a-backup.md)

    [Work with SELinux](work-with-selinux.md)
