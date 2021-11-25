## Does Drill can create tables?

Yes, Drill can create a table, but only as a result of another query — **CTAS** (_create table as_).

Tables can be created only **in file system** (local, distributed. S3 — is not known, but probably it doesn't), **in some [workspace](https://drill.apache.org/docs/workspaces/)**, for example:  

```CREATE TABLE dfs.tmp.`amazing` AS [query]```  

but not:  

```CREATE TABLE dfs.`tmp/amazing` AS [query]```

**Drill can't create tables in Hive, HBase etc.**

To create some table, the workspace should be set as _writable_ in plugin config, for example
```
"tmp": {
      "location": "/tmp",
      "writable": true,
       }
```

Table can be saved in 5 formats:
* csv, tsv, psv
* parquet
* json

[Documentation](https://drill.apache.org/docs/create-table-as-ctas/) 

## Does Drill can drop tables?

Yes, Drill can drop tables, but as and with table creation — only **in file system** and **in some [workspace](https://drill.apache.org/docs/workspaces/)** .

For example:

```DROP TABLE dfs.tmp.`amazing` ```

but not:

```DROP TABLE dfs.`tmp/amazing` ```

[Documentation](https://drill.apache.org/docs/drop-table/)

## Does Drill can update/insert/delete data?

No, Drill can't modify any table.


## Does Drill can browse a file system?

Yes, Drill can. `SHOW FILES` command will show folders and files that are visible to Drill for query purposes.

``` SHOW FILES [ FROM filesystem.directory_name | IN filesystem.directory_name ] ```

For example:

``` SHOW FILES FROM dfs.`tmp/logs` ```

[Staring from Drill 1.15.0](https://drill.apache.org/docs/querying-the-information-schema/#tables), Drill returns files available for querying in file-based data sources by next command:

``` select * from INFORMATION_SCHEMA.`files` ```

```
+-------------+------------------+----------------+-----------+---------------+--------------+---------+--------+-------+-------+------------+-----------------------+-------------------------+
| SCHEMA_NAME | ROOT_SCHEMA_NAME | WORKSPACE_NAME | FILE_NAME | RELATIVE_PATH | IS_DIRECTORY | IS_FILE | LENGTH | OWNER | GROUP | PERMISSION |      ACCESS_TIME      |    MODIFICATION_TIME    |
+-------------+------------------+----------------+-----------+---------------+--------------+---------+--------+-------+-------+------------+-----------------------+-------------------------+
| dfs.default | dfs              | default        | user      | user          | true         | false   | 2      | drill  | drill  | rwx-wx-wx  | 2021-03-23 16:14:59.0 | 2021-03-23 16:15:13.932 |
| dfs.default | dfs              | default        | tmp       | tmp           | true         | false   | 2      | drill  | drill  | rwxrwxrwx  | 2021-03-23 16:15:07.0 | 2021-05-20 14:02:24.619 |
| dfs.default | dfs              | default        | opt       | opt           | true         | false   | 0      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:18:17.0 | 2021-03-23 16:18:17.786 |
| dfs.default | dfs              | default        | apps      | apps          | true         | false   | 4      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:15:08.0 | 2021-03-23 16:52:58.224 |
| dfs.default | dfs              | default        | test      | test          | true         | false   | 2      | drill  | drill  | rwxr-xr-x  | 2021-05-12 10:46:10.0 | 2021-05-12 14:29:49.184 |
| dfs.default | dfs              | default        | var       | var           | true         | false   | 1      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:15:25.0 | 2021-03-23 16:15:25.204 |
| dfs.root    | dfs              | root           | user      | user          | true         | false   | 2      | drill  | drill  | rwx-wx-wx  | 2021-03-23 16:14:59.0 | 2021-03-23 16:15:13.932 |
| dfs.root    | dfs              | root           | tmp       | tmp           | true         | false   | 2      | drill  | drill  | rwxrwxrwx  | 2021-03-23 16:15:07.0 | 2021-05-20 14:02:24.619 |
| dfs.root    | dfs              | root           | opt       | opt           | true         | false   | 0      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:18:17.0 | 2021-03-23 16:18:17.786 |
| dfs.root    | dfs              | root           | apps      | apps          | true         | false   | 4      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:15:08.0 | 2021-03-23 16:52:58.224 |
| dfs.root    | dfs              | root           | test      | test          | true         | false   | 2      | drill  | drill  | rwxr-xr-x  | 2021-05-12 10:46:10.0 | 2021-05-12 14:29:49.184 |
| dfs.root    | dfs              | root           | var       | var           | true         | false   | 1      | drill  | drill  | rwxr-xr-x  | 2021-03-23 16:15:25.0 | 2021-03-23 16:15:25.204 |
| dfs.tmp     | dfs              | tmp            | logs      | logs          | true         | false   | 1      | drill  | drill  | rwxrwxrwt  | 2021-03-23 16:45:01.0 | 2021-03-23 16:45:01.56  |
| dfs.tmp     | dfs              | tmp            | lptest    | lptest        | true         | false   | 1      | drill  | drill  | rwxr-xr-x  | 2021-05-17 09:11:47.0 | 2021-05-17 09:12:16.502 |
+-------------+------------------+----------------+-----------+---------------+--------------+---------+--------+-------+-------+------------+-----------------------+-------------------------+
```


[Documentation](https://drill.apache.org/docs/show-files/)

## How to get info about memory usage and limits?

Look at Drill UI main page, for example https://localhost:8047/ or make a query:

```select * from sys.`memory` ```
```
The result will be something like this:
+-------------------+-----------+--------------+------------+----------------+--------------------+------------+
|     hostname      | user_port | heap_current |  heap_max  | direct_current | jvm_direct_current | direct_max |
+-------------------+-----------+--------------+------------+----------------+--------------------+------------+
| node1.cluster.com | 31010     | 68068336     | 2147483648 | 5048576        | 19211              | 4294967296 |
+-------------------+-----------+--------------+------------+----------------+--------------------+------------+
```