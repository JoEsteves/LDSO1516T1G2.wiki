On this section it's presented an overview of the web resources which are organized in modules. The access permissions to those modules (user privileges) and the supported HTTP methods and corresponding JSON responses (if exist) are also described.

### 1. Architecture Overview 

On this section it's provided a list of the necessary modules and a description for each one of them.

| Module | Description |
|--------|--------|
| **M01: Authentication and Profile** | Web resources associated with authentication and profile management, which includes the following system features: login / logout, recovery credentials, consult and edition of profile information. |
| **M02: Registration** | Web resources associated with the users registration via Facebook (using features from **Module M08**) or by creating an account on CityFix. |
| **M03: Ticketing Management** | Web resources associated with ticketing management (tickets uploading, updating and deletion, change current state, etc.). |
| **M04: Ticketing Voting and Validation** | Web resources associated with the tickets voting system and validation, such as: forwarding the ticket to the corresponding entities, increase or decrease the ticket's owner reputation depending on the ticket's content (appropriate or inappropriate). |
| **M05: Users Administration** | Web resources associated with the users administration, including: consultation and search of users, removal or blocking accounts and access details. |
| **M06: Entities** | Web resources associated with problems solving by entities, such as: receiving notifications of new tickets and manage them (change their current state, close the ticket, etc.). | 
| **M07: Google Maps API Integration** | Web resources associated with the detection of the user's current location when uploading a ticket. |
| **M08: Facebook API Integration** | Web resources associated with the authentication (**Module M01**) or users registration (**Module M02**) via Facebook. |
| **M09: Search** | Web resources associated with searching public information, such as users, entities or tickets. |

Table 1: Modules

### 2. Privileges

On this section is defined the permissions used in the modules to establish the conditions of access to resources.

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

##### R01: Login

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/login</code> |
| **Description** | This web resource corresponds to a view. The user fills the login form and, if success, receives a response and then redirects to the user profile. If an error occurs the user receives an error message and continues on the login page. |
| **Method** | POST |
| **Request Body** | +username: String |
| | ?password: String |
| **Response Body** | JSON101 |
| **Permissions** | OWN |

##### R02: Logout Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/logout</code> |
| **Description** | This web resource corresponds to an action. The user clicks on the logout button and, if success, redirects to the main page. If an error occurs the user is redirected to the tickets page with an error message. |
| **Method** | POST |
| **Request Body** | +logout: String |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

##### R03: Recover Credentials Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/recover_credentials</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature sends an email with a link to the specified user with the procedures to recover its authentication credentials. After the email is sent, the user is redirected to the reset password page. |
| **Method** | POST |
| **Request Body** | +email: String |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

##### R04: Reset Password

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/reset_password</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a form where the user can type his new password (after clicking on the sent link by email). |
| **Method** | GET |
| **Request Body** | +token: String |
| **Permissions** | OWN |

##### R05: Reset Password Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/reset_password</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature resets the password of a certain user. |
| **Method** | POST |
| **Request Body** | +token: String |
| | ?password: String |
| **Redirects** | ... (success) |
| | R04 (error) |
| **Permissions** | OWN |

##### R06: Edit Profile Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/edit_profile</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature changes the information about an user and, if successful, redirects the user to this own profile or, in case of failure, to the user edition form. |
| **Method** | POST |
| **Request Body** | +userID: Integer |
| | ?name: String |
| | ?email: String |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

#### 3.2 M02: Registration

##### R07: Sign Up Form

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/sign_up</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a form where the user can register in the system. |
| **Method** | GET |
| **Permissions** | OWN |

##### R08: Sign Up Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/edit_profile</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature register a user in the system and, if successful, redirects the user to the Sign In page or, in case of failure, to the Sign Up form. |
| **Method** | POST |
| **Request Body** | +username: String |
| | ?password: String |
| | ?name: String |
| | ?email: String |
| **Redirects** | R01 (success) |
| | R08 (error) |
| **Permissions** | OWN |

##### R09: Sign Up with Facebook Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/sign_up_fb</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature enables the user to sign up using a Facebook account. |
| **Method** | POST |
| **Request Body** | ...: ... |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

#### 3.3 M03: Ticketing Management

##### R10: List Ticket(s)

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/tickets</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a list of tickets and when a user clicks in one of them, it pops up a window with the corresponding ticket information. If the request is specified a **ticketID** then that ticket information will appear. Otherwise it will be a list of tickets.|
| **Method** | GET |
| **Parameters** | +ticketID: Integer (optional) |
| AJAX Calls | ... | 
| UI | ... |
| **Permissions** | PUB (limited info) or OWN (detailed info) |

##### R11: Add Ticket

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/add_ticket</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a form where the user can add a ticket to the system. |
| **Method** | GET |
| **Permissions** | OWN |

##### R12: Add Ticket Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/add_ticket</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature registers a new ticket in the system. |
| **Method** | POST |
| **Request Body** | title: String |
| | categoryID: Integer  |
| | description: Text |
| | entitiesIDs: Array |
| | statusID: Integer |
| | location: String |
| | images: Array |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

##### R13: Edit Ticket

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/edit_ticket</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a form where the user can edit a ticket. |
| **Method** | GET |
| **Parameters** | +ticketID: Integer (optional) |
| **Permissions** | OWN |

##### R14: Edit Ticket Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/edit_ticket</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature updates a ticket. |
| **Method** | POST |
| **Request Body** | title: String |
| | categoryID: Integer  |
| | description: Text |
| | entitiesIDs: Array |
| | statusID: Integer |
| | location: String |
| | images: Array |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

##### R15: Remove Ticket Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/remove_ticket</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case it removes a ticket from the system and the response is represented using HTTP codes. |
| **Method** | POST |
| **Request Body** | ticketID: Integer |
| **Returns** | 200 OK |
| | 404 Not Found |
| **Permissions** | OWN |

##### R16: My Tickets

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/my_tickets</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a list of tickets which belong to the logged user. |
| **Method** | GET |
| **Permissions** | OWN|

#### 3.4 M04: Ticketing Voting and Validation

##### R17: List Tickets (Moderator View)

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/tickets_mod</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed a list of tickets for the moderator to validate (if necessary) and increase or decrease users reputation. |
| **Method** | GET |
| **Permissions** | MOD|

##### R18: Vote on Ticket Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/vote_ticket</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system. In this case, this web feature enables the user to vote on a ticket. |
| **Method** | POST |
| **Request Body** | ticketID: Integer |
| | userID: Integer |
| | option: Integer |
| **Permissions** | OWN |

##### R19: Validate Ticket Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/validate_ticket</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system. In this case, this web feature enables the moderator to validate a ticket (when some doubts arise). |
| **Method** | POST |
| **Request Body** | ticketID: Integer |
| **Permissions** | MOD |

##### R20: Increase / Decrease Reputation Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/reputation</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system. In this case, this web feature enables the moderator increase or decrease an user's reputation based on his published tickets (appropriate or inappropriate). |
| **Method** | POST |
| **Request Body** | userID: Integer |
| | points: Integer |
| **Permissions** | MOD |

#### 3.5 M05: Users Administration

##### R21: List Users

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/users</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed the list of users and their relevant information. This view may be different depending on the user privileges. |
| **Method** | GET |
| **Permissions** | ADM, OWN, PUB |

##### R22: View User

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/user</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed the information concerning a certain user. |
| **Method** | GET |
| **Parameters** | +userID: Integer |
| **Permissions** | ADM, OWN, PUB |

##### R23: Remove User

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/remove_user</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case it removes an user from the system and the response is represented using HTTP codes. |
| **Method** | POST |
| **Request Body** | userID: Integer |
| **Returns** | 200 OK |
| | 404 Not Found |
| **Permissions** | ADM |

#### 3.6 M06: Entities

##### R24: List Entities

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/entities</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed the list of entities and their relevant information. |
| **Method** | GET |
| **Permissions** | OWN, PUB |

##### R25: Edit Entity Form

| Title | Description |
|------|-------------|
| **URL** | <code>/app/view/entities</code> |
| **Description** | This web resource corresponds to a view. On this view is displayed the edition form for a certain entity and its corresponding information. |
| **Method** | GET |
| **Parameters** | entityID: Integer |
| **Permissions** | ENT |

##### R26: Edit Entity Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/edit_entity</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature changes the information about an entity and, if successful, redirects to the entity profile or, in case of failure, to the edit entity form. |
| **Method** | POST |
| **Request Body** | +entityID: Integer |
| | ?name: String |
| | ?categoryID: Integer |
| | ?photo: File |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | ENT |

##### R27: Remove Entity Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/remove_entity</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature removes an entity from the system. |
| **Method** | POST |
| **Request Body** | +entityID: Integer |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | ADM |

#### 3.7 M07: Google Maps API Integration

##### R28: Google Maps Location Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/action/gmaps</code> |
| **Description** | This web resource corresponds to an action. This allows the system to get information about a certain location using Google Maps API. |
| **Method** | GET |
| **Parameters** | +location: String |
| **Permissions** | OWN |

#### 3.8 M08: Facebook API Integration

##### R29: Facebook Get User Data Action

| Title | Description |
|------|-------------|
| **URL** | <code>/app/api/fb_register</code> |
| **Description** | This web resource corresponds to an action, i.e perform changes to the information system and in the end there is a redirection to another web resource. In this case, this web feature gets relevant data about an user using his Facebook account. |
| **Method** | POST |
| **Request Body** | +fbSessionID: Integer |
| **Redirects** | ... (success) |
| | ... (error) |
| **Permissions** | OWN |

#### 3.9 M09: Search

##### R30: Search Tickets

| Title | Description |
|------|-------------|
| **URL** | <code>/app/api/search_tickets</code> |
| **Description** | This web resource allows the user to search for tickets. |
| **Method** | GET |
| **Parameters** | +ticket_title: String |
| **Response Body** | JSON901 |
| **Permissions** | PUB, OWN |

##### R31: Search Users

| Title | Description |
|------|-------------|
| **URL** | <code>/app/api/search_users</code> |
| **Description** | This web resource allows an user to search for other users. |
| **Method** | GET |
| **Parameters** | +username: String |
| **Response Body** | JSON902 |
| **Permissions** | PUB, OWN |

##### R32: Search Entities

| Title | Description |
|------|-------------|
| **URL** | <code>/app/api/search_entities</code> |
| **Description** | This web resource allows an user to search for entities. |
| **Method** | GET |
| **Parameters** | +entity_name: String |
| **Response Body** | JSON903 |
| **Permissions** | PUB, OWN |

### 4. JSON/XML Types

#### JSON101: Login: {result}[]

```js
{ 
   "result": [
      {
         "value": "true",
         "url": "app/view/profile",
      }
   ]
}
```

#### JSON901: Search Tickets: {tickets}[]

```js
{ 
   "tickets": [
      {
         "ticketID": 1,
         "title": "There's a hole in the way",
         "category": "Road Problems",
         "description": "Please cover this hole.",
         "status": "Active",
         "location": "Disaster Street, 666",
         "user": "Peter Parker"
      }
   ]
}
```

#### JSON902: Search Users: {users}[]

```js
{ 
   "users": [
      {
         "userID": 1,
         "username": "holebreaker",
         "name": "Peter Parker",
         "email": "peterparker@gmail.com",
         "User Type": "Moderator"
      }
   ]
}
```

#### JSON903: Search Entities: {entities}[]

```js
{ 
   "entities": [
      {
         "entityID": 1,
         "name": "Hole Covers, Lda.",
         "category": "Road Problems",
         "email": "info@holecovers.com"
      }
   ]
}
```