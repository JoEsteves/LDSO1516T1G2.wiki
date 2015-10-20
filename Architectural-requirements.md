###Table of Contents




###1. Introduction

CityFix is a social app that makes people feel and live their own city more. Using this application  users  will be  able  to  help  fixing some  of  their  city  problems.  For  example,  a  person walks through the same streets  everyday  and detects the same problems without being fixed (broken water pipes, missing traffic signs, etc), by using the application the user can upload a picture of that problem and it will be redirected to the responsible authorities. 

The  person  can  upload the  pic  using  our  web  app  or  when  it  gets  home  on  its  personal computer. This report aims to give the reader an idea of the system and its architecture, as well as  the  interactions  between  the  components.  The  document  includes  the  logical  and technological architecture, the main design decisions and technologies to be used.


###2. Technological architecture

The  technologies  on  Table  1  where  chosen  for  two  main  reasons:  product  and
development efficiency, by choosing the newest technologies in its stable versions.


|Technology    |Version |
| -------------|:------:|
|Bootstrap     |3.3.5   |
|Angular       |1.4.7   |
|PostgreSQL    |9.4.5   |
|Ruby on Rails |4.2     |

Table 1 - Technologies

****Bootstrap  -  free and open-source collection of tools for creating websites and web applications. It contains HTML- and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. It aims to ease the development of dynamic websites and web applications.

****AngularJS - open-source web application framework maintained by Google and by a community of individual developers and corporations to address many of the challenges encountered in developing single-page applications. It aims to simplify both the development and the testing of such applications by providing a framework for client-side model–view–controller (MVC) and model–view–viewmodel (MVVM) architectures, along with components commonly used in rich Internet applications.

****PostgreSQL - an object-relational database management system with an emphasis on extensibility and on standards-compliance. As a database server, its primary function is to store data securely, supporting best practices, and to allow for retrieval at the request of other software applications. It can handle workloads ranging from small single-machine applications to large Internet-facing applications with many concurrent users.



****Ruby On Rails - model–view–controller (MVC) framework, providing default structures for a database, a web service, and web pages. It encourages and facilitates the use of web standards such as JSON or XML for data transfer, and HTML, CSS and JavaScript for display and user interfacing. In addition to MVC, Rails emphasizes the use of other well-known software engineering patterns and paradigms, including convention over configuration (CoC), don't repeat yourself (DRY), and the active record pattern.


###3. Logical architecture

###4. Physical architecture

Our initial design decisions were made upon choosing the right technologies. For a quick, responsive interface development, we chose Bootstrap. Enforcing this decision is the fact that we will not use a native mobile app - instead we will use a Web app.
We chose Rails over Grails, since we want a MVC based framework, upon which we will stack other technologies like AngularJS. To support this decision is the fact that other than server requests we don’t have many asynchronous actions, and the requests itself should be simple and fast. To counter the need for heavy requests and asynchronous requests we will use promises and web workers.

The database of our preference is PostgreSQL rather than MongoDB since we are more comfortable with relational databases and since our database needs fits PostgreSQL better.
 
We will have an authentication system to control security violations and other abuses on the system.
We decided upon a logging system on administrative actions to better manage potential conflicts on administrative action. We'll also have input verification with error handling on JSON (server response).