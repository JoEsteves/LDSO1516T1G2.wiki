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

##### Table 1 - Technologies

* **Bootstrap**  -  free and open-source collection of tools for creating websites and web applications. It contains HTML- and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. It aims to ease the development of dynamic websites and web applications.

* **AngularJS** - open-source web application framework maintained by Google and by a community of individual developers and corporations to address many of the challenges encountered in developing single-page applications. It aims to simplify both the development and the testing of such applications by providing a framework for client-side model–view–controller (MVC) and model–view–viewmodel (MVVM) architectures, along with components commonly used in rich Internet applications.

* **PostgreSQL** - an object-relational database management system with an emphasis on extensibility and on standards-compliance. As a database server, its primary function is to store data securely, supporting best practices, and to allow for retrieval at the request of other software applications. It can handle workloads ranging from small single-machine applications to large Internet-facing applications with many concurrent users.



* **Ruby On Rails** - model–view–controller (MVC) framework, providing default structures for a database, a web service, and web pages. It encourages and facilitates the use of web standards such as JSON or XML for data transfer, and HTML, CSS and JavaScript for display and user interfacing. In addition to MVC, Rails emphasizes the use of other well-known software engineering patterns and paradigms, including convention over configuration (CoC), don't repeat yourself (DRY), and the active record pattern.


###3. Logical architecture

Our systems is built on the Ruby on Rails framework. The data connection to the PostgreSQL database is handled by this framework. Upon it we have the business model with the the functionalities grouped by function and by model. We use angular to develop the controllers and also jquery to handle the views.

![](https://github.com/JoEsteves/LDSO1516T1G2/blob/master/images/Logical%20Architecture.png)

##### Image 1 - System’s logical architecture


###4. Physical architecture

Our initial design decisions were made upon choosing the right technologies. For a quick, responsive interface development, we chose Bootstrap. Enforcing this decision is the fact that we will not use a native mobile app - instead we will use a Web app.
We chose Rails over Grails, since we want a MVC based framework, upon which we will stack other technologies like AngularJS. To support this decision is the fact that other than server requests we don’t have many asynchronous actions, and the requests itself should be simple and fast. To counter the need for heavy requests and asynchronous requests we will use promises and web workers.

The database of our preference is PostgreSQL rather than MongoDB since we are more comfortable with relational databases and since our database needs fits PostgreSQL better.
 
We will have an authentication system to control security violations and other abuses on the system.
We decided upon a logging system on administrative actions to better manage potential conflicts on administrative action. We'll also have input verification with error handling on JSON (server response).

![](https://github.com/JoEsteves/LDSO1516T1G2/blob/master/images/Rails%20Dir.jpg)

##### Image 2 - Directory Structure

Now let’s explain the purpose of each directory:

app - It organizes your application components. It's got subdirectories that hold the view (views and helpers), controller (controllers), and the backend business logic (models).

app/controllers - The controllers subdirectory is where Rails looks to find the controller classes. A controller handles a web request from the user.

* **app/helpers** - The helpers subdirectory holds any helper classes used to assist the model, view, and controller classes. This helps to keep the model, view, and controller code small, focused, and uncluttered.

* **app/models** - The models subdirectory holds the classes that model and wrap the data stored in our application's database. In most frameworks, this part of the application can grow pretty messy, tedious, verbose, and error-prone. Rails makes it dead simple!

* **app/view** - The views subdirectory holds the display templates to fill in with data from our application, convert to HTML, and return to the user's browser.

* **app/view/layouts** - Holds the template files for layouts to be used with views. This models the common header/footer method of wrapping views. In your views, define a layout using the <tt>layout:default</tt> and create a file named default.html.erb. Inside default.html.erb, call <% yield %> to render the view using this layout.

* **components** - This directory holds components, tiny self-contained applications that bundle model, view, and controller.

* **config** - This directory contains the small amount of configuration code that your application will need, including your database configuration (in database.yml), your Rails environment structure (environment.rb), and routing of incoming web requests (routes.rb). You can also tailor the behavior of the three Rails environments for test, development, and deployment with files found in the environments directory.

* **db** - Usually, your Rails application will have model objects that access relational database tables. You can manage the relational database with scripts you create and place in this directory.
doc - Ruby has a framework, called RubyDoc, that can automatically generate documentation for code you create. You can assist RubyDoc with comments in your code. This directory holds all the RubyDoc-generated Rails and application documentation.

* **lib** - You'll put libraries here, unless they explicitly belong elsewhere (such as vendor libraries).

* **log** - Error logs go here. Rails creates scripts that help you manage various error logs. You'll find separate logs for the server (server.log) and each Rails environment (development.log, test.log, and production.log).

* **public** - Like the public directory for a web server, this directory has web files that don't change, such a s JavaScript files (public/javascripts), graphics (public/images), stylesheets (public/stylesheets), and HTML files (public).

* **test** - The tests you write and those that Rails creates for you, all goes here. You'll see a subdirectory for mocks (mocks), unit tests (unit), fixtures (fixtures), and functional tests (functional).

* **tmp** - Rails uses this directory to hold temporary files for intermediate processing.
vendor - Libraries provided by third-party vendors (such as security libraries or database utilities beyond the basic Rails distribution) go here.

![](https://github.com/JoEsteves/LDSO1516T1G2/blob/master/images/Physical%20Architecture.png)

##### Image 3 -   UML Deployment Diagram


###5. Key design decisions

A key design decision that was made while planning the implementation of this project was to base the architecture on a proven web development framework. We chose Ruby on Rails for a number of reasons:

It is a Model-View-Controller (MVC) framework, with clear separation of concerns between the presentation (web) layer, web services and database

It emphasizes well-known software engineering paradigms by focusing on convention over configuration and don't-repeat-yourself (DRY) principles, among others

Because it brings a high level of functionality out-of-the-box, it accelerates the development of software applications and, thus, is considered agile-oriented

Still concerning technological choices, AngularJS was chosen to fulfill the gap between server-side generated pages and the need to have a high degreen of interactivity on the project's pages, running on the browser. In order to better separate the DOM structure of the generated HTML pages from the functionality and interactivity provided by the Javascript code that will run on those pages, we decided a framework like AngularJS would be very relevant. As such, this framework will allow us to implement an MVC pattern on the client-side, with major benefits in terms of separation of concerns.

We should also add that Security and Logging are also important parts of the architecture, and as such, will be considered in all layers of the implementation.

