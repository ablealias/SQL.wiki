Difference between **_Primary Key_** and **_Unique key_**

1. **_Behavior:_** Primary Key is used to identify a row (record) in a table whereas Unique-key is to prevent duplicate values in a column (with the exception of a null entry).

2. **_Indexing:_** By default Sql-engine creates Clustered Index on primary-key if not exists and Non-Clustered Index on Unique-key.

3. **_Nullability:_** Primary key does not include Null values whereas Unique-key can.

4. **_Existence:_** A table can have at most one primary key but can have multiple Unique-key.

5. **_Modifiability:_** You can’t change or delete primary values but Unique-key values can.

A **_clustered index_** is a `special type of index that reorders the way in which records in the table are physically stored`. Therefore table can have only one clustered index. The leaf nodes of a clustered index contain the data pages.

A **_nonclustered index_** is a `special type of index in which the logical order of the index does not match the physical stored order of the rows on disk`. The leaf node of a nonclustered index does not consist of the data pages. Instead, the leaf nodes contain index rows.