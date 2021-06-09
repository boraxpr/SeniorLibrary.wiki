# /Models/Stat.cs
This table is a set of Username and downloaded books <br>
Because MySQL is relational DB, downloaded books are kept by string concatenation <br>
The concatenation happens every time user download any books (See /Pages/Requests/Download.cshtml.cs) <br>

# Book download counts 
Book.downloadCount+=1 every time user download a book <br>