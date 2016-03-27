This is a brief help page on some of the most basic SQL statements:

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


**SELECT**

SELECT _column_name_,_column_name_

FROM _table_name_;

SELECT * FROM _table_name_;

**WHERE**

SELECT _column_name,column_name_

FROM _table_name_

WHERE _column_name operator value_;

**AND**

SELECT * FROM _table_name_

WHERE _column_name_='value'

AND _column_name_='value';

**OR**

SELECT * FROM _table_name_

WHERE _column_name_='value'

AND (_column_name_='value' OR _column_name_='value);

**INSERT INTO**

INSERT INTO _table_name_

VALUES (_value1,value2,value3_,...);

**UPDATE**

UPDATE _table_name_

SET _column1=value1,column2=value2_,...

WHERE _some_column=some_value_;