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

3) What Http Verb is used to communicate with the server?