1) How does KO create a new book object to bind to the form elements?

The self.newBook function creates a new object and sets its form elements as observables which can be bound form elements. The code looks like this:

     self.newBook = {
         Author: ko.observable(),
         Genre: ko.observable(),
         Price: ko.observable(),
         Title: ko.observable(),
         Year: ko.observable()
     }
2) How does that object get sent to the server?

The object is sent to the server with an ajax helper function

     ajaxHelper(booksUri, 'POST', book).done(function (item) {
        self.books.push(item);
     });

3) What Http Verb is used to communicate with the server?

POST is the Http Verb used to communicate with the server.