For data scraping we use Python’s standard library for regular expressions, [re](https://docs.python.org/3.4/library/re.html), along with [BeautifulSoup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/) and [Requests](http://docs.python-requests.org/en/latest/user/quickstart/). Install both with:

    pip3 install beautifulsoup4
    pip3 install requests


First, get the HTML content from the website by passing the website’s url into requests.get() and saving this in a variable. We use the Dallas Cowboys’ roster as an example.

    url = “http://espn.go.com/nfl/team/roster/_/name/dal”
    r = requests.get(url)

Then, pass the contents of this return value to Beautiful Soup.

    soup = BeautifulSoup(r.content)

Beautiful Soup now has the HTML and you can begin parsing and scraping it. You can use your browser’s Inspect Element tool to find the target data within the HTML. Passing in a particular HTML tag and associated classes to Beautiful Soup’s `find_all()` function will return the parsed HTML. For example with the following HTML:
 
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
 
You can collect every table row with the classes  `oddrow` and `player-28-5209` with:  
 
	`data = soup.find_all("tr", { “class” : “oddrow player-28-5209”})`

However, not every line has the same set of classes. To find all table rows with player information we use regular expressions to characterize the pattern used throughout the document:

	`data = soup.find_all("tr", class_=re.compile("player-28"))`

This grabs every table row that has `player-28` in one of its classes. Now we extract the data within each table cell (`td` tag) with:
 
    	for player in data :
            	for attribute in player :
                	attribute = attribute.contents	# extract data between tags
                	print (attribute)  
 
This data was then stored in a json file and eventually used to populate the dynamic webpages.



***


Next: [Creating The Models](https://github.com/DavidBarron/cs373-idb/wiki/Creating-The-Models)
