# /Pages
In this directory, every sub-folder inside = 1 Index Page.<br>
For examples, /Pages/Download <br>
When you go to [http://localhost:44313/Download](http://localhost:44313/Download)<br>
You will arrive at Index.cshtml (Front-end) + Index.cshtml.cs (Back-end) <br>

### What makes Razor Pages easy to use is If-Else, For loop, etcs, all conditions can be used in .cshtml file front-end.<br>
* ### Conditions can be use to filter table values.<br>
* ### C# programming can be used in .cshtml -> You can declare a variable or Use variables from Back-end by using @VariableName. <br>
* ### This is because the web is dynamic.<br>
* ### However, there is a restriction. Front-End is run after Back-End. And Back-End only run just once at the arrival<br>
Therefore, You cannot make a change to the Back-end from .cshtml<br>
For examples, You create a string `String example = "Hello from back-end"` at .cshtml.cs (Back-end) <br>
After that, In .cshtml, You get the string `@Model.example` and changed it to "Hello from front-end" <br>
No matter what, The string will always be showed as "Hello from back-end" because back-end is run just once before the front-end.<br>

### How to send back-end values to front-end
Just declare it. <br>
When you want to use data from database. Be sure to Get them first OnGet. <br>
You can get any tables or any variables as much as you want. Just declare it then find it in the front-end by @Model.YouVariable. <br>

### How to send front-end values (Web forms) to back-end
The variable must be bind in the back-end. <br>
In the back-end, declare [BindProperty] above the variable that you want to bind. <br>
After that, the "id" in the URL will be bind to this object. <br>
Read more about model binding : [https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding?view=aspnetcore-5.0](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding?view=aspnetcore-5.0)

