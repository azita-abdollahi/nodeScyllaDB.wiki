## Basic Commands

Here are some basic commands you can use in CQLSH:

```CQL
- SELECT * FROM system_schema.keyspaces; // This command retrieves all keyspaces in the ScyllaDB database.

- DESCRIBE KEYSPACE; // This command provides information about the structure of a specific keyspace.

- DESC KEYSPACE; // This is another way to describe a keyspace.

- SELECT * FROM system_schema.tables WHERE keyspace_name = 'testKS'; // This command retrieves all tables in a specific keyspace (in this case, 'testKS').

- use 'testKS'; // This command switches to a specific keyspace (in this case, 'testKS').

- SELECT * FROM Person; // This command retrieves all records from the 'Person' table.

- DROP TABLE [IF EXISTS] keyspace_name.table_name; //is used to immediately and irreversibly remove a table, along with all data contained in the table(The IF EXISTS clause is optional and prevents an error from occurring if the specified table does not exist.)

- DROP KEYSPACE [IF EXISTS] keyspace_name; //is used to immediately and irreversibly remove a keyspace, including all tables, functions, and data it contains.(The IF EXISTS clause is optional and prevents an error from occurring if the specified keyspace does not exist.)

```



## Special Commands

CQLSH also supports a number of special commands that are not part of CQL. One such command is SOURCE, which reads the contents of a file and executes each line as a CQL statement or special cqlsh command:

```CQL
cqlsh> SOURCE '/home/thobbs/commands.cql'
```

[[0\]](https://opensource.docs.scylladb.com/stable/cql/cqlsh.html)

## Explaining Commands

To get information about CQLSH commands, you can use the HELP command. For example:

```CQL
cqlsh> HELP SHOW VERSION
```

This will explain what the `SHOW VERSION` command does and how to use it [[1\]](https://cassandra.apache.org/doc/latest/cassandra/tools/cqlsh.html).

## Running CQL Files

You can run CQL files (.cql) from within CQLSH. If you are not logged in to CQLSH, you can use the `-f` option to execute commands from a file:

```CQL
cqlsh -u 'my_username' -p 'my_password' -f /mydir/myfile.cql
```

If you are logged in to CQLSH, you can use the SOURCE command:

```CQL
SOURCE '/mydir/myfile.cql'
```

[[1\]](https://stackoverflow.com/questions/22495409/how-to-run-cql-files-cql-from-within-cqlsh)

## Running CQLSH In Docker

```shell
- docker compose exec -it scylla nodetool status testKS // This command checks the status of a specific keyspace (in this case, 'testKS') in a ScyllaDB instance running in a Docker container.

- docker compose exec -it scylla cqlsh -u admin -p admin // This command starts a CQLSH session with a ScyllaDB instance running in a Docker container.
```



## Conclusion

This guide provides a basic introduction to working with CQLSH commands in ScyllaDB. For more in-depth information, refer to the [ScyllaDB documentation](https://docs.scylladb.com/stable/) and [Keyspace, table, and column information | CQL for DSE 6.0 (datastax.com)](https://docs.datastax.com/en/dse/6.0/cql/cql/cql_using/useQuerySystemTable.html).