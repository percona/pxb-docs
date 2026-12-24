# Connection and privileges needed

Percona XtraBackup needs to be able to connect to the database server and
perform operations on the server and the datadir when creating a
backup, when preparing in some scenarios and when restoring it. In order to do
so, there are privileges and permission requirements on its execution that
must be fulfilled.

Privilege refers to the operations that a system user is permitted to do in
the database server. They are set at the database server and only apply to
users in the database server.

Permissions are those which permits a user to perform operations on the system,
like reading, writing or executing on a certain directory or start/stop a
system service. They are set at a system level and only apply to system
users.

When xtrabackup is used, there are two actors involved: the user invoking the
program - a system user - and the user performing action in the database
server - a database user. Note that these are different users in different
places, even though they may have the same username.

All the invocations of xtrabackup in this documentation assume that the system
user has the appropriate permissions, and you are providing the relevant options
for connecting the database server - besides the options for the action to be
performed - and the database user has adequate privileges.

## Connect to the server

Run *xtrabackup* as the operating system user that owns the server's files.
On a package installation, this user is `mysql`. See
[Operating system user for xtrabackup](backup-os-user.md) for details.
Use the following command:

```bash
xtrabackup --user=DVADER --password=14MY0URF4TH3R --backup \
--target-dir=/data/bkps/
```

The `--user` and `--password` options set the database user and the password
for the connection.

If you don’t use the `--user` option, *Percona XtraBackup* will assume
the database user whose name is the system user executing it.

### Other connection options

According to your system, you may need to specify one or more of the following
options to connect to the server:

| Option | Description                                                  |
|------------|------------------------------------------------------------------|
| -port      | Use this port when connecting to the database with TCP/IP        |
| -socket    | Use this socket when connecting to the local database.           |
| -host      | Use this host when connecting to the database server with TCP/IP |

These options are passed to the mysql child process without
alteration, see `mysql --help` for details.

!!! note
 
    In case of multiple server instances, the correct connection parameters
    (port, socket, host) must be specified in order for xtrabackup to talk to
    the correct server.

### Connect with OpenID Connect authentication

If the database account uses OpenID Connect (OIDC) authentication, pass an ID token file instead of a password:

```bash
xtrabackup --user=bkpuser \
--authentication-openid-connect-client-id-token-file=/root/.oidc/id_token.jwt \
--backup --target-dir=/data/bkps/
```

For details, see [OpenID Connect authentication](openid-connect-authentication.md).

## Privileges needed

Once connected to the server, in order to perform a backup you need
`READ` and `EXECUTE` permissions at a filesystem level in the server’s datadir.
Run *xtrabackup* as the `mysql` user or as a user in the `mysql` group to get
this access. See
[Operating system user for xtrabackup](backup-os-user.md).

The database user needs the following privileges to back up tables or databases:

* `RELOAD` and `FLUSH_TABLES` in order to run `FLUSH TABLES WITH READ LOCK`.

* The `BACKUP_ADMIN` privilege is needed to query the
performance_schema.log_status table, and run `LOCK INSTANCE FOR BACKUP`,
`LOCK BINLOG FOR BACKUP`, or `LOCK TABLES FOR BACKUP`. The `BACKUP_ADMIN` privilege is required to use the [Page tracking](page-tracking.md) feature.

* `REPLICATION CLIENT` in order to obtain the binary log position,

* `CREATE TABLESPACE` in order to import tables (see Restoring Individual Tables),

* `PROCESS` in order to run `SHOW ENGINE INNODB STATUS` (which is
mandatory), and optionally to see all threads which are running on the
server (see FLUSH TABLES WITH READ LOCK option),

* `REPLICATION_SLAVE_ADMIN` in order to start/stop the replication threads in a replication
environment,

* `CREATE` privilege in order to create the
PERCONA_SCHEMA.xtrabackup_history database and
table,

* `ALTER` privilege in order to upgrade the
PERCONA_SCHEMA.xtrabackup_history database and
table,

* `INSERT` privilege in order to add history records to the
PERCONA_SCHEMA.xtrabackup_history table,

* `SELECT` privilege in order to use
`--incremental-history-name` or
`--incremental-history-uuid` in order for the feature
to look up the `innodb_to_lsn` values in the
PERCONA_SCHEMA.xtrabackup_history table.

* `SELECT` privilege on the [keyring_component_status table :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/performance-schema-keyring-component-status-table.html) to view the attributes and status of the installed keyring component when in use.

* `SELECT` privilege on the [replication_group_members table :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/performance-schema-replication-group-members-table.html) to validate if the instance is part of group replication cluster.

A SQL example of creating a database user with the minimum privileges required to take full backups would be:

```sql
CREATE USER 'bkpuser'@'localhost' IDENTIFIED BY 's3cr%T';
GRANT BACKUP_ADMIN, PROCESS, RELOAD, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'bkpuser'@'localhost';
GRANT SELECT ON performance_schema.log_status TO 'bkpuser'@'localhost';
GRANT SELECT ON performance_schema.keyring_component_status TO bkpuser@'localhost';
GRANT SELECT ON performance_schema.replication_group_members TO bkpuser@'localhost';
FLUSH PRIVILEGES;
```

### Query the privileges

To query the privileges that your database user has been granted at the console of the server execute:

```sql
SHOW GRANTS;
```

or for a particular user with:

```sql
SHOW GRANTS FOR 'db-user'@'host';
```

It will display the privileges using the same format as for
the [GRANT statement :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/show-grants.html).

Note that privileges may vary across versions of the server. To list the
exact list of privileges that your server support (and a brief description
of them) execute:

```sql
SHOW PRIVILEGES;
```

!!! admonition "See also"

    [Permissions needed](permissions.md)

