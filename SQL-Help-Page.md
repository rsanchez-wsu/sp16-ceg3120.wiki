This is a brief SQL help page for the novice database programmer.

**What is SQL**

SQL is a standard language for accessing and manipulating databases.

**SQL Injection**

SQL injection refers to an injection attack where an attacker can execute malicious SQL statements that control a web application’s database server.  Anyone attempting to code a database should become familiar with this subject.

**PRIMARY KEY CONSTRAINT**

The PRIMARY KEY constraint uniquely identifies each record in a database table.  Primary keys must contain UNIQUE values.  A primary key column cannot contain NULL values.  Most tables should have a primary key, and each table can have only one primary key.


**FOREIGN KEY CONSTRAINT**

A FOREIGN KEY in one table points to a PRIMARY KEY in another table.


**NOT NULL CONSTRAINT**

The NOT NULL constraint enforces a column to NOT accept NULL values. The NOT NULL constraint enforces a field to always contain a value. This means that you cannot insert a new record, or update a record without adding a value to this field.

**UNIQUE CONSTRAINT**

The UNIQUE constraint uniquely identifies each record in a database table.  The UNIQUE and PRIMARY KEY constraints both provide a guarantee for uniqueness for a column or set of columns.  A PRIMARY KEY constraint automatically has a UNIQUE constraint defined on it.


**SELECT**  The SELECT statement is used to select data from a database.

SELECT _column_name_,_column_name_

FROM _table_name_;

SELECT * FROM _table_name_;

**WHERE**  The WHERE clause is used to filter records.

SELECT _column_name,column_name_

FROM _table_name_

WHERE _column_name operator value_;

**AND**  The AND operator displays a record if both the first condition AND the second condition are true.

SELECT * FROM _table_name_

WHERE _column_name_='value'

AND _column_name_='value';

**OR**  The OR operator displays a record if either the first condition OR the second condition is true.

SELECT * FROM _table_name_

WHERE _column_name_='value'

AND (_column_name_='value' OR _column_name_='value);

**INSERT INTO**  The INSERT INTO statement is used to insert new records in a table.

INSERT INTO _table_name_

VALUES (_value1,value2,value3_,...);

**UPDATE**  The UPDATE statement is used to update records in a table.

UPDATE _table_name_

SET _column1=value1,column2=value2_,...

WHERE _some_column=some_value_;

**Like**  The LIKE operator is used to search for a specified pattern in a column.

SELECT column_name(s)

FROM table_name

WHERE column_name LIKE pattern;

**SQL Wildcard Characters**  A wildcard character can be used to substitute for any other character(s) in a string.

%	A substitute for zero or more characters

_	A substitute for a single character

SELECT * FROM Inventory

WHERE Sportswear LIKE 'jac%';

**Between**  The BETWEEN operator is used to select values within a range.

SELECT column_name(s)

FROM table_name

WHERE column_name BETWEEN value1 AND value2;

**SQL Aliases**  SQL aliases are used to temporarily rename a table or a column heading.

SELECT column_name AS alias_name

FROM table_name;

