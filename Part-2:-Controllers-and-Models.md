1) What are the names of your controller methods? The AuthorsController contains methods with the following names: public IQueryable GetAuthors(), public async Task GetAuthor(int id), public async Task PutAuthor(int id, Author author), public async Task PostAuthor(Author author), public async Task DeleteAuthor(int id), protected override void Dispose(bool disposing), and private bool AuthorExists(int id).

The BooksController contains methods with the following names: public IQueryable GetBooks(), public async Task GetBook(int id), public async Task PutBook(int id, Book book), public async Task PostBook(Book book), public async Task DeleteBook(int id), protected override void Dispose(bool disposing), and private bool BookExists(int id).

2) How many tables will your database contain?

Two, one for Authors and one for Books.

3) What model types did you create, and what do they store?

The model types that I created were two classes and a DBContext. The classes store data for instances of that class. The Author class holds two types of data, "Id" and "Name". The Book class holds seven data types, Id, Title, Year, Price, Genre, AuthorID and Author. The BookServiceContext is a DbContext that holds datasets for Authors and Books
