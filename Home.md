Mysql has different system variables to configure, one can't change those without thinking of its side effect.

https://dev.mysql.com/doc/refman/8.0/en/performance-schema-system-variable-tables.html

### global_variables

 select * from global_variables where VARIABLE_NAME like '%commit%';

