1) What attribute makes a one way data binding?

The data-bind attribute enables data-binding with ko.observable data.

2) What attribute creates a list of elements?

A list is created in the view with the unordered list html tags, and foreach binding binds the data to that list by telling Knockout to loop through all of the contents of the books array and create a new list element for each book. 

3) What URL does the JavaScript use to load the data from the server? What method is called in your server code?

The URL that JavaScript uses to load the data from the server is "~/bundles/app". The method called in the server code is @Scripts.Render(). So the whole statement for calling the server data looks like this:

     @section scripts {
       @Scripts.Render("~/bundles/app")
     }