Welcome to the M3_WebServiceDataload wiki!

This application is designed to use with the M3 WebServices (MWS) or Lawson WebServices (LWS) to load data in to M3 via the webservices.
It requires .Net and Excel.  It doesn't require an install.

It will take a spreadsheet which contains the URL to the .wsdl file, a username and password and finally a method you want to call (Parameters tab).

It will take the wdsl and compile it in to an assembly, it will load the assembly and then generate the input columns in the data tab of the spreadsheet when you click on the Generate Spreadsheet button.

Populate the columns, and then you can use the Import Data button to read the data from the spreadsheet.

I can't take credit for the compile code - much of it was pieced together from several different stackoverflow posts.

See http://potatoit.kiwi/2015/09/13/webservice-dataload/ for more details on usage.

Enjoy!