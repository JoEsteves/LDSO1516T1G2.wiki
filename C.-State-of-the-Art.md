### 1. Technologies

#### 1.1 Node JS

The main idea of Node.js is using non-blocking, event-driven I/O to remain lightweight and efficient in the face of data-intensive real-time applications that run across distributed devices.

##### 1.1.1 Advantages

* Building fast, scalable network applications;
* Capable of handling a huge number of simultaneous connections with high throughput;
* Asynchronous I/O.

##### 1.1.2 Disadvantages

* Bad concurrency primitives;
* Single-Threaded;
* Lack of maturity;
* Reliance on stringly-typed programming;
* Hard to make things fault-tolerant;
* JavaScript's semantics and culture.

##### 1.1.3 Summary

*Good Use Cases*

* JSON APIs;
* Single page apps;
* Shelling out to unix tools;
* Streaming data;
* Soft Realtime Applications.

*Bad Use Cases*

* CPU heavy apps;
* Simple CRUD / HTML apps.

#### 1.2 Angular JS

AngularJS is a structural framework for dynamic web apps. It lets using HTML as template language and extend HTML's syntax to express the application's components clearly and succintly. Also, Angular's data binding and dependency injection eliminate much of the code it has to be written.

##### 1.2.1 Advantages

* Provides capability to create Single Page Application in a very clean and maintainable way;
* Provides data binding capability to HTML thus giving user a rich and responsive experience;
* Code is unit testable;
* Uses dependency injection and make use of separation of concerns;
* Provides reusable components;
* Less code and more functionality;

##### 1.2.2 Disadvantages

* Not secure - being JavaScript only framework, applications written are not safe. Server side authentication and authorization is must to keep an application secure;
* Not degradable - if the user disables JavaScript then the user will just see the basic page and nothing more.

#### 2. Applications

### References

| Key | Reference |
|-----|-----------|
| DebugLmd11 | Debuggable Limited (2011), *Felix's Node.js Convincing the boss guide*. Available at :link: http://nodeguide.com/convincing_the_boss.html [Accessed Oct. 2015].|
| Capan14 | Tomislav Capan (2014), *Why The Hell Would I Use Node.js? A Case-by-Case Tutorial*. Available at :link: http://www.toptal.com/nodejs/why-the-hell-would-i-use-node-js [Accessed Oct. 2015].|
| Quora14 | Quora (Sep. 2014), *What are the disadvantages of using Node.js?*. Available at :link: https://www.quora.com/What-are-the-disadvantages-of-using-Node-js [Accessed Oct. 2015].|
| TutPoint15 | Tutorials Point (2015), *AngularJS - Overview*. Available at :link: http://www.tutorialspoint.com/angularjs/angularjs_overview.htm [Accessed Oct. 2015].|