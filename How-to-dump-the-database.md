Here is the command you should use to dump the postgresql database:

    $pg_dump --host=[host] --username=[username] [database_name] > [dump_file_name].sql

Replace the fields between [] by the right values. 

A password will be asked.

Regarding the [dump_file_name] field, we have set a convention:

    [type]_[year]_[month]_[day].sql

For instance:

    prod_2015_10_31.sql