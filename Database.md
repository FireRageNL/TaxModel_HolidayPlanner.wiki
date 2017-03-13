### Entity-Relationship Diagram

![Entity-Relationship Diagram](http://i.imgur.com/9ddCl0z.png)

Users and employees are completely the same, but in programming terms we call them users. The **users** entity will contain various information about all the employees, such as first name, last name and email address. Users can be assigned to one or more groups. 

**Example:** Peter is a developer but at the same time also part of the business team. This means Peter needs to be part of the developers team as well as the business team. 

But what about his vacation requests? Does Peter has to be approved by both management teams? Yes. Both of the team managers needs to approve Peter's request because this will come in handy if the company grows bigger and the communication will be more difficult.

***

Employees can submit their proposed days off. Managers (users with approval rights) can review these requests and either accept or decline them. When a managers approves a certain request the request will be added to the **ApprovedRequests** entity. This can come in handy when you want to look up who was not working on a certain date.

The **WorkDays** entity is responsible for all the (not surprising) work days. Every row in that entity contains flags like isSpecialDay (example: Wedding day), isMandatoryFree (example: Christmas) etc.

The HolidayPlanner application will support multiple languages. These languages can be manually added and maintained in the **Translations** entity. Therefore multiple people around the world can use our application. 