This section includes the complete script to create the database, including all the necessary SQL to the definition of all constraints, indexes, and triggers. It also includes the SQL for populating and testing the database with plausible values for the attributes.

### 1. Database and Relations Creation

#### 1.1 Tables

**Administrators**

```sql
CREATE TABLE Administrators (
   administratorID    INTEGER,
   CONSTRAINT admin_pk PRIMARY KEY (administratorID),
   CONSTRAINT admin_user_fk FOREIGN KEY (administratorID) 
   REFERENCES Users(userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Countries**

```sql
CREATE TABLE Countries (
   countryID    INTEGER,
   name STRING,
   tag STRING,
   CONSTRAINT country_pk PRIMARY KEY (countryID),
   CONSTRAINT tag_u UNIQUE (tag)
);
```