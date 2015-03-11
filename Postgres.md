
###### PSQL Commands
```sql
# Connecting to a database using PSQL
psql -h localhost -p 5432 -U zalando -d zalando
```



###### Quiting PSQL
```sql
# Connecting to a database
\q
```

###### Changing schema path
```sql
ALTER ROLE zalando SET search_path TO zfadvice_data, public;
````

###### Listing schema
```sql
\dn
```

