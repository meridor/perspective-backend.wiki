Perspective Shell has built-in SQL support. Currently only SELECT queries work but this can change soon. To execute SQL query just type it and press Enter:
```
perspective>select * from instances where name like '%test-vm%';
```
You may also want to execute queries in batch mode:
```
$ PERSPECTIVE_API_URL='http://api.example.com/' perspective --query 'select * from flavors where vcpus > 2'
```
To see a list of available tables type (**will be available soon**):
```
perspective>select tables();
```

To list available columns of a table type (**will be available soon**):
```
perspective>select columns('table_name');
```

### Supported SQL features
* Inner and outer joins (ON and USING clauses)
* WHERE clause
* ORDER BY clause
* GROUP BY clause
* HAVING clause
* LIMIT clause
* Functions

You may want to take a look at the [SQL grammar file](https://github.com/meridor/perspective-backend/blob/master/perspective-sql/src/main/antlr4/org/meridor/perspective/sql/SQLParser.g4).

### Built-in functions
SQL engine has the following built-in functions:

| Name | Description | Example |
| --- | --- | --- |
| ABS | Number absolute value | ABS(-1) |
| TYPEOF | Returns whether argument has specified type | TYPEOF(3, 'integer') |
| VERSION | Returns API version | VERSION() |
