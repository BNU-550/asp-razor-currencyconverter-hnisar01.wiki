# ASP.Net Web Applications
## Task 2 (2 marks) 
 
Research and explain what ASP.NET Scaffolding is and why it is useful

[Scaffolding is the process when the software creates the CRUD classes that allow create, read, update and delete
for a specific model ]

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[Razor Contoso](https://github.com/BNU-550/asp-razor-contoso-hnisar01)
![All student details](https://github.com/BNU-550/asp-razor-contoso-hnisar01/blob/master/wwwroot/Images/all%20together%20details.JPG )

## Task 3 (4 marks) Overposting

Overposting is an attack on a website that interprets model binding to a request, used to set values on a server that the
developer did not expect. Such as if you have an input that if the user inputs something which = true let the application continue
however a malicious user can set it to false allowing the application be a fallen victim to overposting. The way to protect against this is:
Using a bindattribute on an action method
Use editable or BindNever on the model
Use many models
Use a base class
Use ModelMetadateTypeAttribute


## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

![sorting/filtering students](https://github.com/BNU-550/asp-razor-contoso-hnisar01/blob/master/wwwroot/Images/sorting.JPG )
![searching for student](https://github.com/BNU-550/asp-razor-contoso-hnisar01/blob/master/wwwroot/Images/searching.JPG )
-	Paging the student results
![student statistics](https://github.com/BNU-550/asp-razor-contoso-hnisar01/blob/master/wwwroot/Images/statistics.JPG )

[Razor Contoso](https://github.com/BNU-550/asp-razor-contoso-hnisar01)