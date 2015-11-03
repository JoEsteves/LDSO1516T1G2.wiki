On this section it's presented an overview of the web resources which are organized in modules. The access permissions to those modules (user privileges) and the HTTP methods and JSON responses are also described.

### 1. Architecture Overview 

On this section it's provided a list of the necessary modules and a description for each one of them.

| Module | Description |
|--------|--------|
| **M01: Authentication and Profile** | Web resources associated with authentication and profile management, which includes the following system features: login / logout, recovery credentials, consult and edition of profile information. |
| **M02: Registration** | Web resources associated with the users registration via Facebook (using features from **Module M08**) or by creating an account on CityFix. |
| **M03: Ticketing Management** | Web resources associated with ticketing management (tickets uploading, updating and deletion, change current state, etc.). |
| **M04: Voting** | Web resources associated with the tickets voting system. |
| **M05: Ticketing Validation** | Web resources associated with the tickets validation, such as: forwarding the ticket to the corresponding entities, increase or decrease the ticket's owner reputation depending on the ticket's content (appropriate or inappropriate). |
| **M06: Users Administration** | Web resources associated with the users administration, including: consultation and search of users, removal or blocking accounts and access details. |
| **M07: Entities** | Web resources associated with problems solving by entities, such as: receiving notifications of new tickets and manage them (change their current state, close the ticket, etc.). | 
| **M08: Google Maps API Integration** | Web resources associated with the detection of the user's current location when uploading a ticket. |
| **M09: Facebook API Integration** | Web resources associated with the authentication (**Module M01**) or users registration (**Module M02**) via Facebook. |
| **M010: Search** | Web resources associated with searching public information, such as users, entities or tickets. |

Table 1: Modules

### 2. Privileges

| Identifier | Name | Description |
|------------|------|-------------|
| **PUB** | Public | Unprivileged user group |
| **OWN** | Owner | Own user (owner or same user) |
| **MOD**| Moderator | Moderator's group |
| **ENT** | Entity | Entity's group |
| **ADM** | Administrator | Administrators group |

Table 2: Privileges

### 3. Modules

On this section is presented each of the features for all modules (the URL, HTTP methods, possible parameters, user interfaces - or JSON responses in a usage of APIs scenarios).

#### 3.1 M01: Authentication and Profile

**R01: Login**

TODO: Tables of web resources