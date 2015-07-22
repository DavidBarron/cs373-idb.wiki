#Running Unit Tests from Website

The python os.system() command allows for a command to be issued and run in a subshell. In the views.py function that emits the HTTP response, the command that is normally issued to run the django tests can be run using this function call, specifying the file the output should go to. The tests will run as they usually do, and once that the process  terminates, the output file can be opened, read into string to be sent off with the response, and loaded dynamically onto the HTML.

#404 Page

The 404 Page is reached when the URL of a desired page does not match any of the patterns specified in urls.py or when a page that does match a pattern tries to load information before sending its HTTP response but an error is encountered in the views.py function. This error handling is implemented by having the former error traverse the url patterns until it caught in the final 404 catch-all pattern and the latter by including try/except blocks inside the views functions.   

***

Next: [Search](https://github.com/DavidBarron/cs373-idb/wiki/Search)