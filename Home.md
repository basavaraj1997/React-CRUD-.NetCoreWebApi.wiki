Welcome to the React-CRUD-.NetCoreWebApi wiki!

Building a CRUD Application with React and ASP.NET Core Web API
In this tutorial, we will build a simple CRUD (Create, Read, Update, Delete) application using React for the front-end and ASP.NET Core Web API for the back-end. This application will allow us to perform basic database operations on a list of books, including adding new books, editing existing ones, viewing the list of books, and deleting them.

Prerequisites
Before we begin, make sure you have the following software installed on your computer:

Node.js
Visual Studio Code or any other code editor of your choice
.NET Core SDK
Getting Started
First, let's create a new ASP.NET Core Web API project. Open a terminal or command prompt and run the following commands:

javascript
 
dotnet new webapi -n BookStore.API
cd BookStore.API
Next, let's create a new database using SQL Server. Open Microsoft SQL Server Management Studio and create a new database named crud. Then, run the following SQL script to create a new table named Books:

scss
 
CREATE TABLE Books (
    Id INT PRIMARY KEY IDENTITY(1,1),
    Title NVARCHAR(MAX),
    Author NVARCHAR(MAX),
    PublicationDate DATETIME DEFAULT GETDATE(),
    ISBN NVARCHAR(MAX)
);
Now, let's configure the connection string to our database. Open the appsettings.json file and update the DefaultConnection string with your SQL Server details, including the user ID and password.

json
 
"ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=crud;User Id=your_user_id;Password=your_password;"
},
Next, let's create a new controller named BooksController in our project. Right-click on the Controllers folder and select "Add" > "Controller". Choose "API Controller with actions, using Entity Framework" and click "Add".

In the next window, choose our Books table as the Model class and BookStore.API.Data.BookStoreContext as the Data context class. Click "Add" to generate the controller and related files.

Creating the React App
Now that we have our backend setup, let's create a new React app for the front-end. Open a new terminal or command prompt and run the following commands:

 
npx create-react-app react-crud
cd react-crud
Next, let's install the required dependencies for our app:

 npm install axios bootstrap react-bootstrap react-router-dom
Building the Front-End
Building the Back-End
