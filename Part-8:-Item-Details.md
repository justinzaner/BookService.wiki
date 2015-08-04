1) What ko function manages the detail binding?

The detail observable in the view model (self.detail = ko.observable()) manages data binding for the details. This data is then passed to the view. For example, detail().AuthorName in the view is bound to the data from the detail observable in the view model.

2) How does the code know whether or not to display details?
The following code:

     <!-- ko if:detail() --> <!-- /ko -->

3) When does the application load the book details? What action triggers the loading?

The applicaiton 