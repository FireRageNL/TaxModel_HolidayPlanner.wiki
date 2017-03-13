For the first sprint we planned to implement the functionality to login. Each user has a priority level (1, 2 or 3) which indicates if the user is a 'regular' user, a manager or the boss.

When a user logs in there will be checked whether a user has the rights to manage other employees requests. When an employee has logged in they can only indicate on which day(s) they want to be free. When the user has the rights to manage other users requests they are able to decide whether the employee will be free or not. 

A manager is able to request for days off as well and his boss will approve or deny those requests.

###  User (leave requestor)

![An image of the flowchart of the first sprint](http://i.imgur.com/ANinxUl.png)

**Scenario (leave requestor):**

Peter logs in and lands on the portal where he can decide what to do. Peter wants to check his pending requests and their status by going to the overview page. He sees that two of his requests are approved and one is denied. Peter now needs to request another week off so he can still go on vacation with his family. He goes to the page where he can enter a new request for a specific date.

### Manager & Boss (leave approver)

![An image of the flowchart of the first sprint](http://i.imgur.com/7OfVvru.png)

**Scenario (leave approver):**

John is a manager and has the rights to approve or deny requests of his employees. When John logs in he can see the pending requests of his employees by clicking on the 'Request Management' page. Here he sees all the pending requests and he can approve or deny those requests. John can also add a comment to give a certain employee more insight why his request is approved or denied. 

Besides approving or denying requests, a manager can also make requests of his own. These requests can only be approved or denied by the big boss himself. 

The big boss can also add requests but those don't need to be approved or denied. The requests filled in by the boss are automatically approved so his employees can see which days he is off work and therefore won't be available.