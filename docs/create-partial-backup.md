# Create a partial backup

xtrabackup supports taking partial backups when the
`innodb_file_per_table` option is enabled.

!!! note

    Partial backups should be restored by importing tables, not using `--copy-back` or `--move-back`. Do not start incremental backups from a partial backup. See [Restore a partial backup](restore-partial-backup.md) for details.

The xtrabackup binary fails if you delete any of the matched or listed tables during the backup.

There are multiple ways of specifying which part of data is backed up:

* Use the `--tables` option to list the table names

* Use the `--tables-file` option to list the tables in a file

* Use the `--databases` option to list the databases

* Use the `--databases-file` option to list the databases

The `--tables` and `--databases` options are not mutually exclusive. XtraBackup applies both filters. XtraBackup checks the database filter first.

* A database that is not in the `--databases` list is skipped. XtraBackup skips this database even if a table in the database matches `--tables`.

* A database listed as `databasename` is backed up in full. In this case, `--tables` does not limit the tables in the database.

* A database listed with tables, such as `databasename.tablename`, is limited to the tables that match `--tables` or the listed tables.

The `--tables-exclude` and `--databases-exclude` options take precedence over these rules. XtraBackup skips a table that matches an exclude filter, even if the include rules select the table.

To limit the backup to specific tables, use only `--tables`, or list each table in `--databases` as `databasename.tablename`.

The following examples assume a database named `test` that contains tables named `t1` and `t2`. Run all the commands as root or use the sudo command.

The following command uses only `--databases`:

```shell
xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
--databases='mysql sys performance_schema test'
```

The following command uses only `--tables`:

```shell
xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
--tables="^test[.]t1"
```

The following command uses both options with a database name. XtraBackup backs up all tables in `mysql`, `sys`, `performance_schema`, and `test`. The `--tables` option does not limit the tables.

```shell
xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
--databases='mysql sys performance_schema test' \
--tables="^test[.]t1"
```

!!! warning

    This command does not back up only `test.t1`. The `--databases` list names `test` without a table. XtraBackup therefore copies every table in `test`, and the `--tables` regular expression does not limit the result. To back up only `test.t1`, list the table as `test.t1` in `--databases`, as in the next example.

The following command uses both options with a table name. XtraBackup backs up the `mysql`, `sys`, and `performance_schema` databases in full. XtraBackup backs up only the `test.t1` table from `test`.

```shell
xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
--databases='mysql sys performance_schema test.t1'
```

=== "`–-tables` option"

    The first method involves the xtrabackup `–tables` option. The option’s
    value is a regular expression that is matched against the fully-qualified database name and table name using the `databasename.tablename` format.
    
    To back up only tables in the `test` database, use the following
    command:
    
    ```shell
    xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
    --tables="^test[.].*"
    ```
    
    To back up only the `test.t1` table, use the following command:
    
    ```shell
    xtrabackup --backup --datadir=/var/lib/mysql --target-dir=/data/backups/ \
    --tables="^test[.]t1"
    ```

=== "`-–tables-file` option"

    The `--tables-file` option specifies a file that can contain multiple table
    names, one table name per line in the file. Only the tables named in the file
    will be backed up. Names are matched exactly, case-sensitive, with no pattern or
    regular expression matching. The table names must be fully-qualified in
    `databasename.tablename` format.
    
    ```shell
    echo "mydatabase.mytable" > /tmp/tables.txt
    xtrabackup --backup --tables-file=/tmp/tables.txt
    ```

=== "`--databases` option"

    The \` –databases\` option accepts a space-separated list of the databases
    and tables to back up in the `databasename[.tablename]` format. In addition to
    this list, make sure to specify the `mysql`, `sys`, and
    
    `performance_schema` databases. These databases are required when restoring
    the databases using xtrabackup –copy-back.
    
    !!! note
       
        Tables processed during the –prepare step may also be added to the backup
        even if they are not explicitly listed by the parameter if they were created
        after the backup started.
    
    ```shell
    xtrabackup --databases='mysql sys performance_schema test ...'
    ```

=== "`--databases-file` option"

    The –databases-file option specifies a file that can contain multiple
    databases and tables in the `databasename[.tablename]` format, one element name per line in the file. Names are matched exactly, case-sensitive, with no pattern or regular expression matching.
    
    !!! note
       
        Tables processed during the –prepare step may also be added to the backup
        even if they are not explicitly listed by the parameter if they were created
        after the backup started.

## Next step

[Prepare the backup](prepare-partial-backup.md){.md-button}