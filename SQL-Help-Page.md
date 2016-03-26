This is a brief help page on some of the most basic SQL statements:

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

