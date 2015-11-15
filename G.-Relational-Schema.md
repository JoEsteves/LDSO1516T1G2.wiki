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

#### 1.2 Attributes Domains

#### 1.3 Tuple CHECKs

### 2. Normalization

Data normalization is a process in which data attributes within a data model are organized to increase the cohesion of entity types. In other words, the goal of data normalization is to reduce and even eliminate data redundancy <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/M.-Bibliography">[Ambler13]</a>.

#### 2.1 Functional Dependencies

#### 2.2 Boyce-Codd Normal Form (BCNF)

```
A relation is in BCNF if for every non-trivial FD X → A, X is a superkey.
```

### 3. Schema Tuning

A Database Tuning is defined as an ongoing process of achieving maximum performance from all components of a database system <a href = "https://github.com/JoEsteves/LDSO1516T1G2/wiki/M.-Bibliography">[Shasha92]</a>