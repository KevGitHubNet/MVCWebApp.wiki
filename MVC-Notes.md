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

