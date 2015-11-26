**Visitor**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US001 |Login |High |As a Visitor I want to login into the system so that I can have access to restricted information |3 |
|US002 |Register |High |As a Visitor I want to register myself so that I can upload new tickets |5 |
|US003 |Password Recovery |Medium |As a Visitor I want to recover my authentication credentials so that I can access the platform if I forget my password or username |3 |
|US004 |List Tickets |Medium |As a Visitor, I want to see a list with a simple view of recent tickets so that I know the most recent activity |2 |
|US005 |Facebook Register |Low |As a Visitor, I want to register myself with my Facebook account so that my basic information is already filled automatically |8 |



**Authenticated**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US101 |Search |Medium |As an User I want to search all public information (entity profiles, etc.) so that I can know who I should contact if there is a problem near my location |5 |
|US102 |View Ticket |High |As an User I want to view a ticket’s content so that I can know if there is a problem near my location and what actually happened |3 |
|US103 |Logout |High |As an Authenticated I want to be able to logout from the system so that I can terminate my session correctly |1 |
|US104 |Profile |Medium |As an Authenticated I want to see and edit my profile so that I can change my basic information and authentication credentials |3 |



**User**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US201 |Add Ticket |High |As an User I want to submit a ticket to the system so that I can show that there’s a problem near my location |3 |
|US202 |Edit Ticket |High |As an User I want to edit a ticket i own in the system so that I can update its information |5 |
|US203 |Remove Ticket |High |As an User I want to remove a ticket I own so that I can hide its content from the public |2 |
|US204 |Associate Category |High |As an User I want to associate a ticket to a category so that it helps to solve a problem |1 |
|US205 |Manual Location |Medium |As an User I want to manually add a location so that I can add a ticket after a situation when I didn’t have internet connection |8 |
|US206 |Automatic Location |High |As an User I want the system to automatically detect my location so that I don’t have to add it manually |8 |
|US207 |Vote |High |As an User I want to vote on a ticket so that I can contribute to the truthfulness of that ticket and its respective user |3 |
|US208 |List My Tickets |Medium |As an User I want to have access to a list of my submitted tickets so that I can keep track of their status |3 |
|US209 |Associate Image to Ticket |High |As an User I want to associate an image to a ticket so that an user or entity can easily detect what’s happening on that location |5 |
|US210 |Ticket Suggestion |Medium |As an User I want to suggest changes to a ticket so that whenever I think an update must be, it shall be considered |5 |
|US211 |Ticket Search |High |As an User I want to search all public tickets so that I can see information on tickets others submitted |3 |



**Moderator**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US301|Validate Tickets |High |As a Moderator I want to validate tickets so that an entity can solve the problem |1 |
|US102 |View Ticket |Medium |As a Moderator I want to change information of a ticket so that I can update the current status, etc |5 |



**Entity**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US401 |Entity tickets |High |As an Entity I want to access the tickets associated with me so that I can take action on solving those problems |3 |
|US402 |Change Ticket State |High |As an Entity I want to change a ticket’s state so that an active user may know the current state of that specific problem |1 |
|US403 |Filter Tickets |Low |As an Entity i want to filter tickets so that I can optimize my schedule |8 |



**Administrator**

|Identifier |Name |Priority |Description |Cost |
|----------|:---:|:-------:|:----------:|:---:|
|US501 |Manage Users |High |As an Administrator I want to manage users so that I can delete or mute an user if necessary |3 |
|US402 |Manage Content |High |As an Administrator I want to manage the system’s content so that whenever a change is necessary, there is permission to do so |5 |
|US403 |Statistics |Low |As an Administrator I want to get statistics so that I can know information about my system |8 |




