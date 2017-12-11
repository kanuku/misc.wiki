[Handy Postgres scripts](https://github.com/pgexperts/pgx_scripts)


###### PSQL Commands
```sql
# Connecting to a database using PSQL
psql -h localhost -p 5432 -U zalando -d zalando
```
#
#

```sql
# Quiting PSQL
\q
```
#
#
```sql
# Changing schema path
ALTER ROLE zalando SET search_path TO zfadvice_data, public;
````
#
#
```sql
# Listing schema
\dn
```

