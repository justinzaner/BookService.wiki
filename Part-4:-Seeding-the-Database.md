1) Describe how you display SQL queries in the debug console.

First I added the LINQ query
     public BookServiceContext() : base("name=BookServiceContext")
     {
         // New code:
         this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);
     }

Then went to /api/books to see the results.

2) What method controls if related entities are loaded?

Related entities normally will not be loaded automatically. The System.Data.Entity.Include extension method is used with eager loading to automatically load related entities.

3) What Columns are used to create relationships between tables?

The Author and AuthorID columns.

4) How does the Entity Framework map key relationships? What are the Model object properties?

The entity framework uses foreign keys to map key relationships between entities. The Model object properties are Author and AuthorID.

5) What problems are caused by Circular References?

Circular references create exceptions because the JSON or XML formatter will fail to serialize the graph.