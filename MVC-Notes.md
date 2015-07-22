## Questions: Adding A View

1. What is a shared view? Which shared view are you using in this application?
a) A shared view is a common layout that is used by all the views. b) /Shared/_Layout_cshtml is the shared view file used in this application. 
2. What is the ViewBag?
It is used to pass information between the view template and the layout file.
3. What does the @html directive do? What does the ActionLink method generate in your page.
When used with the ActionLink method the @html directive is Razor View syntax to link html text with a controller action. 

## Questions: Adding A Model

1. What is DBContext<Movie> (use the C# names "generics" and "collection")?
DbContext is the primary class that is responsible for interacting with data as an object. It contains entity set (DbSet<TEntity>) for all the entities mapped to DB tables. It manages the entity objects during run time, which includes populating objects with data from a database, change tracking, and persisting data to the database. A class derived from DBContext exposes DbSet properties that represent collections of the specified entities (a collection of a generic class) in the context.  
2. What is the {get; set} syntax and what does it do?
This is an accessor method for a property used to perform read/write operations on private members publicly.

## Questions: Configuring Databases

1. How does your DBContext derived class find the database?
By default, the Entity Framework looks for a connection string named the same as the object context class (MovieDBContext for this project). The name of the connection string must match the name of the DbContext class.  If you don't specify a connection string, Entity Framework will create a LocalDB database in the users directory with the fully qualified name of the DbContextclass (in this case MvcMovie.Models.MovieDBContext). Note: You can name the database anything you like, as long as it has the .MDF suffix. For example, we could name the database MyFilms.mdf. 
2. Where are ConnectionStrings stored?
The connection string can be found and edited from the root Web.config file of your project. Inside the connectionString tags.
3. What is the format for a connection string? The name of the connection string must match the name of the DbContext class. 

## Questions: Scaffolding Controllers

1. What file handles validation for numbers in this application?
/Scripts/jquery.validate.js
2. What is the razor directive to repeat each movie?
@foreach found in the /Views/Movies/Index.cshtml file
3. In what folder is your database stored?
In the root Web.config file between the connectionString tags(.mdf - db schema and data).

## Questions: Understanding Scaffolding Controllers

1. Which HTTP verb is used to load Edit form? GET??
2. Which HTTP verb is used to store updates? POST??
3. Name 4 Razor directives that can help build a form to edit an item in your model. Describe what each of them do.
a)b)

## Questions: Adding Search

1. Does the Search function use a Get or Post? Why?
2. How does the controller filter the movie results?
3. How does the controller know if the user just pressed search (or looking at all the movies)?

## Questions: Migrations and Seeding

1. What is the method that creates the initial values in the database? The Seed method. Within the Package Manager Console window, type the command 'add-migration <description>'.
2. Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist? The Seed method runs with every migration and so rows cannot be inserted that already exist in the table of the database. The "upsert" operation prevents errors that would happen if you try to insert a row that already exists, but it overrides any changes to data that you may have made while testing the application.
3. What two methods must you run to migrate your database both forward and backward? In movies.cs use the up method for upward migration and the down method for downward migration.

## Questions: Migrations

1. What C# language feature manages validation?
2. What property tells you if the model has errors or not?
3. What Razor attributes help to generate error messages in the view?

## Questions: Migrations and Seeding

1. How does the application indicate that a movie is not found?
2. How does the application confirm delete operations?
3. How do you create an action method whose name does not match the URL?