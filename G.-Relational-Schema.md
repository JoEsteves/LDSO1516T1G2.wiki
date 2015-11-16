On this section it's presented the Relational Schema obtained from the Conceptual Model designed on the previous section <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/F.-Conceptual-Model">F. Conceptual Model</a>, the normalization study for all relation schemas and the schema tuning.

### 1. Relational Schema

The relational schema may be presented through a Physical Data Model (PDM or Physical Data Model) using UML notation <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/M.-Bibliography">[Ambler13]</a>, or otherwise (e.g. SQL), to make clear the attributes' domains and the tuple CHECKs . The relational schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

Relational schemas can also be specified using the following compact notation:

| Notation |
|---------|
| Table1(<u>id</u>, attribute NOT NULL) | 
| Table2(<u>id</u>, attribute → Table1 NOT NULL) |
| Table3(<u>id1</u>, id2 → Table2, attribute UNIQUE NOT NULL) |
| Table4((<u>id1</u>, <u>id2</u>) → Table3, id3, attribute) |

Table 1: Relational Schema compact notation

#### 1.1 Physical Data Model

On Figure 1, it's presented the Relational Schema through a Physical Data Model obtained from the <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/F.-Conceptual-Model">Conceptual Model</a>.

![](https://github.com/JoEsteves/LDSO1516T1G2/blob/master/images/Relational%20Schema.png)

Figure 1: Physical Data Model

Below it's presented the Relational Schema according to compact notation used in Table 1 (with the respective domains).

| Relations |
|-------|
| Administrators(<u>administratorID</u>: INTEGER → Users) |
| Countries(<u>countryID</u>: INTEGER, name: STRING, tag: STRING) |
| Entities(<u>entityID</u>: INTEGER, name: STRING, tag: STRING, description: STRING, categoryID: INTEGER → EntitiesCategories) |
| EntitiesCategories(<u>categoryID</u>: INTEGER, name: STRING, description: STRING) |
| EntitiesImages(<u>entityImageID</u>: INTEGER, max_width: INTEGER, max_height: INTEGER, entityID: INTEGER → Entities) |
| Images(<u>imageID</u>: INTEGER, upload_date: DATE, alt: STRING, path: STRING) |
| Locations(<u>locationID</u>: INTEGER, latitude: INTEGER, longitude: INTEGER, street: STRING, gmaps: FALSE, countryID: INTEGER → Countries) |
| Moderators(<u>moderatorID</u>: INTEGER, begin_date: DATE) |
| Notifications(<u>notificationID</u>: INTEGER, title: STRING, message: STRING, notification_date: DATE, entityID: INTEGER → Entities, ticketID: INTEGER → Tickets, moderatorID: INTEGER → Moderators) |
| Privileges(<u>privilegeID</u>: INTEGER, name: STRING, description: STRING) |
| Recoveries(<u>recoveryID</u>: INTEGER, userID: INTEGER → Users, recovery_date: DATE, token: STRING, finished: BOOLEAN) |
| RegEmails(<u>regEmailID</u>: INTEGER, subject: STRING, body: TEXT, email: STRING, sent_date: date, userID: INTEGER → Users) |
| Status(<u>statusID</u>: INTEGER, name: STRING, description: STRING) |
| Suggestions(<u>suggestionID</u>, ticketID: INTEGER → Tickets, statusID: INTEGER → Status, sug_date: DATE, description: STRING) |
| Tickets(<u>ticketID</u>: INTEGER, title: STRING, description: TEXT, upload_date: DATE, userID: INTEGER → Users, statusID: INTEGER → Status, categoryID: INTEGER → TicketCategories, locationID: INTEGER → Locations) |
| TicketsCategories(<u>categoryID</u>: INTEGER, name: STRING, description: STRING) |
| TicketsImages(<u>ticketImageID</u>: INTEGER → Images, description: STRING, ticketID: INTEGER → Tickets) |
| TicketsPerEntity(<u>ticketID</u>: INTEGER → Tickets, <u>entityID</u>: INTEGER → Entities, notification_date: DATE, end_date: DATE) |
| Users(<u>userID</u>: INTEGER, name: STRING, username: USERNAME, email: STRING, password: PASSWORD, reg_date: DATE, last_online: DATE, privilegeID: INTEGER → Privileges) |
| UsersImages(<u>userImageID</u>: INTEGER, max_width: INTEGER, max_height: INTEGER, userID: INTEGER → Users) |
| Votes(<u>userID</u>: INTEGER → Users, <u>ticketID</u>: INTEGER → Tickets, vote: BOOLEAN, vote_date: DATE) |

Table 2: CityFix Relational Schema compact notation

#### 1.2 Attributes Domains

| Name | Description |
|---------|----------|
| FALSE | BOOLEAN DEFAULT false |
| GENDER | CHAR 'F' OR 'M' |
| PASSWORD | STRING with at most 60 characters |
| TRUE | BOOLEAN DEFAULT true |
| USERNAME | STRING between 5 and 20 characters | 

Table 3: Attributes Domains

#### 1.3 Tuple CHECKs

##### 1.3.1 Images

```sql
CREATE TABLE Images(
   ...
   upload_date: DATE NOT NULL,
   alt: STRING,
   ...
   CHECK (upload_date = CURRENT_DATE)
);
```

### 2. Normalization

Data normalization is a process in which data attributes within a data model are organized to increase the cohesion of entity types. In other words, the goal of data normalization is to reduce and even eliminate data redundancy <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/M.-Bibliography">[Ambler13]</a>.

#### 2.1 Functional Dependencies

#### 2.2 Boyce-Codd Normal Form (BCNF)

```
A relation is in BCNF if for every non-trivial FD X → A, X is a superkey.
```

### 3. Schema Tuning

A Database Tuning is defined as an ongoing process of achieving maximum performance from all components of a database system <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/M.-Bibliography">[Shasha92]</a>