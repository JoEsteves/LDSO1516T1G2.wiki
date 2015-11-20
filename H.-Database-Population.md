This section includes the complete script to create the database, including all the necessary SQL to the definition of all constraints, indexes, and triggers. It also includes the SQL for populating and testing the database with plausible values for the attributes.

### 1. Database and Relations Creation

#### 1.1 Tables

**Administrators**

```sql
CREATE TABLE Administrators (
   administratorID INTEGER,
   CONSTRAINT admin_pk PRIMARY KEY (administratorID),
   CONSTRAINT admin_user_fk FOREIGN KEY (administratorID) 
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Countries**

```sql
CREATE TABLE Countries (
   countryID INTEGER,
   name STRING,
   tag STRING,
   CONSTRAINT country_pk PRIMARY KEY (countryID),
   CONSTRAINT tag_u UNIQUE (tag)
);
```

**Entities**

```sql
CREATE TABLE Entities (
   entityID INTEGER,
   name STRING,
   tag STRING,
   description TEXT,
   categoryID INTEGER,
   CONSTRAINT entity_pk PRIMARY KEY (entityID),
   CONSTRAINT category_fk FOREIGN KEY (categoryID)
   REFERENCES Categories (categoryID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**EntitiesCategories**

```sql
CREATE TABLE EntitiesCategories (
   categoryID INTEGER,
   name STRING,
   description STRING,
   CONSTRAINT category_pk PRIMARY KEY (categoryID)
);
```

**EntitiesImages**

```sql
CREATE TABLE EntitiesImages (
   entityImageID INTEGER,
   max_width INTEGER,
   max_height INTEGER,
   entityID INTEGER,
   CONSTRAINT entity_image_pk PRIMARY KEY (entityImageID),
   CONSTRAINT entity_image_fk FOREIGN KEY (entityImageID)
   REFERENCES Images (imageID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT entity_fk FOREIGN KEY (entityID)
   REFERENCES Entities (entityID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Images**

```sql
CREATE TABLE Images (
   imageID INTEGER,
   upload_date DATE,
   alt STRING,
   url STRING,
   CONSTRAINT image_pk PRIMARY KEY (imageID)
   REFERENCES Images (imageID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Locations**

```sql
CREATE TABLE Locations (
   locationID INTEGER,
   latitude INTEGER,
   longitude INTEGER,
   street STRING,
   gmaps FALSE,
   countryID INTEGER,
   CONSTRAINT location_pk PRIMARY KEY (locationID),
   CONSTRAINT country_fk FOREGIN KEY (countryID)
   REFERENCES Countries (countryID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Moderators**

```sql
CREATE TABLE Moderators (
   moderatorID INTEGER,
   begin_date DATE,
   CONSTRAINT moderator_pk PRIMARY KEY (moderatorID),
   CONSTRAINT moderator_fk FOREIGN KEY (moderatorID)
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Notifications**

```sql
CREATE TABLE Notifications (
   notificationID INTEGER,
   title STRING,
   message STRING,
   notification_date DATE,
   entityID INTEGER,
   ticketID INTEGER,
   moderatorID INTEGER,
   CONSTRAINT notification_pk PRIMARY KEY (notificationID),
   CONSTRAINT entity_fk FOREIGN KEY (entityID)
   REFERENCES Entities (entityID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT ticket_fk FOREIGN KEY (ticketID)
   REFERENCES Tickets (ticketID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT moderator_fk FOREIGN KEY (moderatorID)
   REFERENCES Moderators (moderatorID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Privileges**

```sql
CREATE TABLE Privileges (
   privilegeID INTEGER,
   name STRING,
   description STRING,
   CONSTRAINT privilege_pk PRIMARY KEY (privilegeID)
);
```

**Recoveries**

```sql
CREATE TABLE Recoveries (
   recoveryID INTEGER,
   userID INTEGER,
   recovery_date DATE,
   token STRING,
   finished BOOLEAN,
   CONSTRAINT recovery_pk PRIMARY KEY (recoveryID),
   CONSTRAINT user_fk FOREIGN KEY (userID)
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**RegEmails**

```sql
CREATE TABLE RegEmails (
   regEmailID INTEGER,
   subject STRING,
   body TEXT,
   email STRING,
   send_date DATE,
   userID INTEGER,
   CONSTRAINT reg_email_pk PRIMARY KEY (regEmailID),
   CONSTRAINT user_fk FOREIGN KEY (userID)
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Status**

```sql
CREATE TABLE Status (
   statusID INTEGER,
   name STRING,
   description STRING,
   CONSTRAINT status_pk PRIMARY KEY (statusID)
);
```

**Suggestions**

```sql
CREATE TABLE Suggestions (
   suggestionID INTEGER,
   ticketID INTEGER,
   statusID INTEGER,
   sug_date DATE,
   description STRING,
   CONSTRAINT suggestion_pk PRIMARY KEY (suggestionID),
   CONSTRAINT ticket_fk FOREIGN KEY (ticketID)
   REFERENCES Tickets (ticketID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT status_fk FOREIGN KEY (statusID)
   REFERENCES Status (statusID) ON UPDATE CASCADE ON DELETE SET NULL
);
```

**Tickets**

```sql
CREATE TABLE Tickets (
   ticketID INTEGER,
   title STRING,
   description TEXT,
   upload_date DATE,
   userID INTEGER,
   statusID INTEGER,
   categoryID INTEGER,
   locationID INTEGER,
   CONSTRAINT ticket_pk PRIMARY KEY (ticketID),
   CONSTRAINT user_fk FOREIGN KEY (userID)
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT status_fk FOREIGN KEY (statusID)
   REFERENCES Status (statusID) ON UPDATE CASCADE ON DELETE SET NULL,
   CONSTRAINT category_fk FOREIGN KEY (categoryID)
   REFERENCES TicketsCategories (categoryID) ON UPDATE CASCADE ON DELETE SET NULL,
   CONSTRAINT location_fk FOREIGN KEY (locationID)
   REFERENCES Locations (locationID) ON UPDATE CASCADE ON DELETE SET NULL
);
```

**TicketsCategories**

```sql
CREATE TABLE TicketsCategories (
   categoryID INTEGER,
   name STRING,
   description STRING,
   CONSTRAINT category_pk PRIMARY KEY (categoryID)
);
```

**TicketsImages**

```sql
CREATE TABLE TicketsImages (
   ticketImageID INTEGER,
   description STRING,
   ticketID INTEGER,
   CONSTRAINT ticket_image_pk PRIMARY KEY (ticketImageID),
   CONSTRAINT ticket_image_fk FOREIGN KEY (ticketImageID)
   REFERENCES Images (imageID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT ticket_fk FOREIGN KEY (ticketID)
   REFERENCES Tickets (ticketID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**TicketsPerEntity**

```sql
CREATE TABLE TicketsPerEntity (
   ticketID INTEGER,
   entityID INTEGER,
   notification_date DATE,
   end_date DATE,
   CONSTRAINT ticket_entity_pk PRIMARY KEY (ticketID, entityID),
   CONSTRAINT ticket_fk FOREIGN KEY (tickerID)
   REFERENCES Tickets (ticketID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT entity_fk FOREIGN KEY (entityID)
   REFERENCES Entities (entityID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Users**

```sql
CREATE TABLE Users (
   userID INTEGER,
   name STRING,
   username STRING,
   email STRING,
   password PASSWORD,
   reg_date DATE,
   last_online DATE,
   privilegeID INTEGER,
   CONSTRAINT user_pk PRIMARY KEY (userID),
   CONSTRAINT privilege_fk FOREIGN KEY (privilegeID)
   REFERENCES Privileges (privilegeID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**UsersImages**

```sql
CREATE TABLE UsersImages (
   userImageID INTEGER,
   max_width INTEGER,
   max_height INTEGER,
   userID INTEGER,
   CONSTRAINT user_image_pk PRIMARY KEY (userImageID),
   CONSTRAINT user_image_fk FOREIGN KEY (userImageID)
   REFERENCES Images (imageID) ON UPDATE CASCADE ON DELETE CASCADE,
   CONSTRAINT user_fk FOREIGN KEY (userID)
   REFERENCES Users (userID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

**Votes**

```sql
CREATE TABLE Votes (
   userID INTEGER,
   ticketID INTEGER,
   vote BOOLEAN,
   vote_date DATE,
   CONSTRAINT user_pk PRIMARY KEY (userID),
   CONSTRAINT ticket_fk FOREIGN KEY (ticketID)
   REFERENCES Tickets (ticketID) ON UPDATE CASCADE ON DELETE CASCADE
);
```

### 2. Database Population

### 3. Triggers

### 4. Stored Procedures