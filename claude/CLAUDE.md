## Database reads: nectar-db-reader only

Never read `.env`, `.env.db` or other credential files.
Ad hoc database read queries (Pipes, Batch Service, Redshift etc.) go through the `nectar-db-reader` MCP server only.
Never open a connection yourself for a read (`psql`, one-off scripts importing `db_connection`/`config` to query, etc.).
For write or DDL queries give the the SQL script to the user for them to run it.
