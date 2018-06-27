[Handy Postgres scripts](https://github.com/pgexperts/pgx_scripts)

##### Check priviliges
```sh
# Check user cannot drop table
psql -h localhost -U app_user -W -d activations -c "begin; drop table activation_data.site; rollback;"


# Check user has no access to 
psql -h localhost -U app_user -W -d activations -c "begin; select * from  activation_data.flyway_schema_history; rollback;"


# can user SELECT
psql -h localhost -U app_user -W -d activations -c "select * from  activation_data.site;"


# Can user INSERT
psql -h localhost -U app_user -W -d activations -c "INSERT INTO activation_data.site(s_name) VALUES   ('martin');"


# Can user UPDATE
psql -h localhost -U app_user -W -d activations -c "update activation_data.site set s_name ='vijay' WHERE s_name = 'martin';"

# Can user DETELE
psql -h localhost -U app_user -W -d activations -c "delete from activation_data.site WHERE s_name ='vijay';"
```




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

