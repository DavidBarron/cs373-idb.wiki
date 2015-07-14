#### Data Scraping 
######Required modules: bs4, requests, re

Regular Expressions (re) is a standard python library and installing both Beautiful Soup and Requests can be done with pip:

`pip3 install beautifulsoup4`


and

`pip3 install requests`

These modules can be imported in your python3 script as below:

`import requests`

`import re`

`from bs4 import BeautifulSoup`

NOTE: The following general procedure was utilized to scrape data for divisions, teams, and players. This section will only use a single team web page from ESPN to collect player data from a team as an example.  

`Example url = http://espn.go.com/nfl/team/roster/_/name/dal`

The first step is getting the HTML content from the website. This is done by passing the url of the website you wish to scrape into requests.get() and saving this in a variable.

    `r = requests.get(url)`

 The second step is to pass the contents of this return value to Beautiful Soup and saving that as well.

    `soup = BeautifulSoup(r.content)`

Beautiful Soup now has the HTML on that page and you are ready to start scraping data.  The 'find_all()' function in BeautifulSoup will likely be you best tool in finding the data you wish to collect. This function takes in a string which is the name of an HTML tag, and other optional arguments like the class associated with that tag. You can find  this HTML code by right clicking on an element in the website you are scraping and selecting the 'inspect element' option. This will open a panel with HTML code and moving your mouse cursor over the code will highlight the element on the page it is responsible for generating. Play around with this and determine if there is a simple pattern you can follow in your desired data. In our case for player data, the information we wanted to collect was displayed in a row-column format. The line of HTML appeared as follows:

    <tr class="oddrow player-28-5209">
        <td>9</td>
        <td>
            <a href="http://espn.go.com/nfl/player/_/id/5209/tony-romo">Tony Romo</a>
        </td>
        <td>QB</td>
        <td>35</td>
        <td>6-2</td>
        <td>230</td>
        <td>13</td>
        <td>Eastern Illinois</td>
    </tr>

I could have told Beautiful Soup to collect information from every 'tr' tag that had an associated  `oddrow player-28-5209` class by doing the following:

    `data = soup.find_all("tr", { “class” : “oddrow player-28-5209”})`

This works fine if every player entry in the page begins with a 'tr' tag and class line, but looking a few lines down you will see this isn't the case as the next player has a class `evenrow player-28-3476` associated with it. This is where Regular Expressions come into play and I can reqrite the previous line as follows:

    `data = soup.find_all("tr", class_=re.compile("player-28"))`

Now we are telling Beautiful Soup that we want to collect information from every 'tr' tag that as a class associated with it that contains the string `player-28`. Finally we have all of the information we wish to collect, and the only thing remaining is to extract that data between the 'td' tags. You can iterate through each data segment using a regular for loop:

        for player in data :
                for attribute in player :
                    attribute = attribute.contents    # extract data between tags
                    print (attribute)

Note that this will print the data between the 'td' tags but you can replace the print line with whatever you'd like, perhaps continue with other processing patters or dumping to a JSON file. 

######For more information visit:

Beautiful Soup: http://www.crummy.com/software/BeautifulSoup/bs4/doc/

Requests: http://docs.python-requests.org/en/latest/user/quickstart/

Regular Expressions: https://docs.python.org/3.4/library/re.html

####Creating the Models
The initial models were created based on the information we wish to collect (discussed in the Models section above) and by following this tutorial: https://apiary.io/blueprint

In order to connect the desire data to our code, specifically for Django, here’s how we setup the entire procedure: We have three classes of models (Division, Team and Player), and the local variables inside each models as the attributes, in order to provide data for each attributes, we have to use “models”, import from django.db, to assign a each variables to the object. Each models have different types of field, to suit our types of data we want to collect, for example, CharField, basically for regular String to display such as name, position or even height (has special “ ‘ “ for inches.), ForeignKey for looking up the map we create the name of the team, since we have same attribute for the Team, so it would be more convenience to lookup the entire object, instead of the string, so that’s how we initialize each models. Intuitively, each models should have the same type of implementation. 
