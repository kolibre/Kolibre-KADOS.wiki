## SQLite3 to PostgreSQL

Below is a one liner to import the sqlite3 into a PostgresSQL database. It's a modification from the original one liner from [Stack Overflow](http://stackoverflow.com/questions/4581727/convert-sqlite-sql-dump-file-to-postgresql/25924065#25924065)

```shell
cat demo.sqlite.dump | sed -e 's/INTEGER PRIMARY KEY AUTOINCREMENT/SERIAL PRIMARY KEY/' | sed -e 's/PRAGMA foreign_keys=OFF;//' | sed -e 's/unsigned big int/BIGINT/g' | sed -e 's/UNSIGNED BIG INT/BIGINT/g' | sed -e 's/BIG INT/BIGINT/g' | sed -e 's/UNSIGNED INT(10)/BIGINT/' | sed -e 's/BOOLEAN/SMALLINT/g' | sed -e 's/boolean/SMALLINT/g' | sed -e 's/UNSIGNED BIG INT/INTEGER/g' | sed -e 's/INT(3)/INT2/g' | sed -e 's/DATETIME/TIMESTAMP/g' | sed -e 's/NUMERIC/DATE/g' | sed -e 's/0000-00-00 00:00:00/1970-01-01 00:00:00/g' | sed '/DELETE FROM sqlite_sequence;/d' | sed -e 's/INSERT INTO "sqlite_sequence" VALUES(.\([a-z]*\).,\([0-9]*\));/ALTER SEQUENCE \1_id_seq RESTART WITH \2;/g' | psql -d <your database>
```

## SQLite3 to MySQL

TODO