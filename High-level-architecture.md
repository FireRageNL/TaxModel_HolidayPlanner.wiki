### Architecture Diagram

![Architectuur Diagram](https://s2.postimg.org/w606fh1ux/Architecture_Diagram.png)

All of our clients are web based and they communicate with the API. The same API has back and forward communication with our MySQL database. API calls return JSON objects that can be used to display data in the frontend of our application. For more information about our API visit our API documentation.

We are using Spring MVC as one of the main building blocks of our application. The Spring web MVC framework provides model-view-controller architecture and ready components that can be used to develop flexible and loosely coupled web applications. The MVC pattern results in separating the different aspects of the application (input logic, business logic, and UI logic), while providing a loose coupling between these elements.

* The **Model** encapsulates the application data.

* The **View** is responsible for rendering the model data and in general it generates HTML output that the client's browser can interpret.

* The **Controller** is responsible for processing user requests and building appropriate model and passes it to the view for rendering.


***


### Initial argumentation
**Concerns**
* Planning the vacation days.
* Keeping track of all the vacation days of the employees.
* Overview of the amount of free days left.
* Amount of available employees on a date.
* User friendly.

**Solutions**

Planning vacation days will be very easy. As an employee you will be able to login and request your vacation days much easier compared to the old fashioned way. Managers will be able to keep track of all the incoming requests in an instant. Compared to using spreadsheets for example, employees don't have the possibility to easily see how many free days they have left. Our application provides a function to easily see how many free days every employee has left. It is also possible to see the amount of available employees on a specific date. And of course, our application will be user friendly so that everyone from anywhere can use our application with the love it deserves.