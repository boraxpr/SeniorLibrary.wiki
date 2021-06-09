Most of important logic is in /Requests/Index.cshtml <br>
The app currently using authenticated role to differentiate table results and functions between each roles <br>
For examples, Admin currently can both approve and download documents <br>

Approval-Download system <br>
_Heavy use of view logic (C# code in /Pages/Index.cshtml.cs)_ <br>
When a request (Entrying object) is create, its Downloadable is default = false <br>
Therefore, no one can download after create a request <br>
To make download available on the view, Downloadable must be changed to true <br>
Admin can see every requests <br>
Lecturer can see only requests that has Lecturer username as BookAdvisor <br> 
Lecturer has an approve button to change Downloadable to true<br>
Students can see only their own requests <br><br>
### From Book (Document) to Entrying (Borrow Request)
The Flow control starts at /Pages/Requests/Create which we lock the BookAdvisor to follow the Book.Advisor <br>
This is make sense because we let user select Book from the table -> Auto-filled Book name, Book Advisor <br>
Currently, there will be an error if user tries to enter Book that does not exist (Not yet for BookAdvisor) <br>
So, There might be an error if user select a book then change the advisor name <br>