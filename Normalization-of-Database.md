Database Normalisation is a technique of **_implementing certain rules to organizing the data in the database_**. Normalization is a systematic approach of decomposing tables to eliminate data redundancy and undesirable characteristics like **_Insertion, Update and Deletion Anamolies_**. 

Normalization is used for mainly two purpose,
* Eliminating reduntant(useless) data.
* Ensuring data dependencies make sense i.e data is logically stored.

Normalization rule are divided into following normal form,

1. First Normal Form
2. Second Normal Form
3. Third Normal Form
4. BCNF

### First Normal Form (1NF)
As per First Normal Form, **_two Rows of data must not contain repeating group of information_** i.e each set of column must have a unique value, such that multiple columns cannot be used to fetch the same row. Each table should be organized into rows, and each row should have a primary key that distinguishes it as unique.
<table>
<th>Student</th><th>Age</th><th>Subject</th>
<tr><td>Adam</td><td>15</td><td>Biology, Maths</td></tr>
<tr><td>Alex</td><td>14</td><td>Maths</td></tr>
<tr><td>Stuart</td><td>17</td><td>Maths</td></tr>
</table>
In First Normal Form, any row must not have a column in which more than one value is saved, like separated with commas. Rather than that, we must separate such data into multiple rows.
<table>
<th>Student</th><th>Age</th><th>Subject</th>
<tr><td>Adam</td><td>15</td><td>Biology</td></tr>
<tr><td>Adam</td><td>15</td><td>Maths</td></tr>
<tr><td>Alex</td><td>14</td><td>Maths</td></tr>
<tr><td>Stuart</td><td>17</td><td>Maths</td></tr>
</table>

### Second Normal Form (2NF)
Before we learn about the second normal form, we need to understand the following −

**_Prime attribute_** − An attribute, which is a part of the prime-key, is known as a prime attribute.

**_Non-prime attribute_** − An attribute, which is not a part of the prime-key, is said to be a non-prime attribute.

If we follow second normal form, **_then every non-prime attribute should be fully functionally dependent on prime key attribute_**. 
As we see the example, to implement Second Normal Form we have to split the table as two because the non-prime field _Subject_ not functionally dependent with _Student_Name_ primary key.

Student Table
<table>
<th>Student</th><th>Age</th><th>Subject_Id</th>
<tr><td>Adam</td><td>15</td><td>1</td></tr>
<tr><td>Adam</td><td>15</td><td>2</td></tr>
<tr><td>Alex</td><td>14</td><td>2</td></tr>
<tr><td>Stuart</td><td>17</td><td>2</td></tr>
</table>

Subject Table
<table>
<th>Subject_Id</th><th>subject</th>
<tr><td>1</td><td>Biology</td></tr>
<tr><td>2</td><td>Maths</td></tr>
</table>

### Third Normal Form (3NF)
Third Normal form applies that every non-prime attribute of table must be dependent on primary key, or we can say that, there **_should not be the case that a non-prime attribute is determined by another non-prime attribute_**. So this transitive functional dependency should be removed from the table and also the table must be in Second Normal form. For example, consider a table with following fields.

**Student_Detail Table :**
<table>
<th>Student_id</th><th>Student_name</th><th>DOB</th><th>Street</th><th>City</th><th>State</th><th>Zip</th>
</table>
In this table _Student_id_ is Primary key, but _street, city and state depends upon Zip_. The dependency between zip and other fields is called **_transitive dependency_**. Hence to apply 3NF, we need to move the street, city and state to new table, with Zip as primary key.

**New Student_Detail Table :**
<table>
<th>Student_id</th><th>Student_name</th><th>DOB</th><th>Zip</th>
</table>

**Address Table :**
<table>
<th>Zip</th><th>Street</th><th>City</th><th>State</th>
</table>
