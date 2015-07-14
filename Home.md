
#Yet Another Football Database
###Team CharlieWork:
Paulo Alves, Samantha Amador, David Barron, Nic Lam, Luis Lopez
  
  
#### Introduction  
This purpose of this report is to describe the process involved in creating a useful website with the use of a variety of tools.  Such tools include HTML, CSS, Bootstrap, Django and Javascript.  This report will take you through the process of developing the API, creating a basic structure for the website's pages, collection of the data needed to populate the individual pages, and the process of obtaining proper hosting for the site.  The end goal will be to have an attractive, useful, and easy to use website.  
  
#### Problem
We are living in a time where information at your fingertips is prevalent.  People have become accustomed to being able to find facts and answers to questions with ease.  All a person has to do to find the name of an actor or year a movie was released is pull up their favorite database website and make a quick search and a couple of clicks and they have their answers.  We have become spoiled as a society with the ease of finding this information.  However, some websites and topics make the information-finding less easy.  
  
There are millions of football fans in the world.  If these football fans want to find information relating to specific players, teams, or divisions, they have to do more than a couple of clicks and a couple of searches.  To find NFL player information on the NFL website one would have to go to the NFL website, find the team the player plays with, go to the team's site, find the team roster, then click on the player name.  There are a similar number of clicks for team information and little information to be found regarding divisions.  Once on a particular player, team, or division page, it is not very easy to find other players, teams, or divisions.  You essentially have to go back and start the process over again.  Even if the process were easy, there is a lot of extra information that crowds the basic stats and facts a person might want to know.  The problem is NFL fans need a database that is quick and easy to use to find the basic facts they need to know.  
  
####Use Cases
Because of the simple and easy to use design of the website, a casual football fan can easily look up basic stats of a particular player, team, or division.  They can start on any of the pages and easily navigate through many different players, teams, and divisions to find the information they desire.  Through each page the user of the website has the opportunity to reach many different destinations.  They can click on the information given for that particular page which will link them to more information regarding that topic and they could follow this process all day to easily access all of the information available on the website regarding NFL players, teams, and divisions.  They could look at photos of players, find heights, find locations of stadiums, find founding dates, and so on for every player, team, or division in the NFL.  
###### Case #1
Alex and his friend Steve are driving in Steve's car to go eat dinner.  Alex asks Steve if he saw the Cowboy's game last night.  Steve says he did and comments on how short one of the opponent's offensive tackles made Tony Romo look when they happened to walk past each other on the field.  Alex says that he is not surprised because the offensive tackle is a couple of inches taller than Tony Romo.  Steve disagrees with Alex and argues that the offensive tackle is the same height as Romo.  They go back and forth for a few seconds and then Alex pulls out his smartphone and goes straight to the yafootballdb.me website.  He quickly finds the information about both players and is able to easily prove to Steve that he is wrong.  
###### Case #2
Tricia and Janette are planning on going to a Tampa Bay Buccaneers home football game.  They have purchased their tickets and are getting ready to drive to the stadium.  When they get in Tricia's car, they realize that neither of them knows where they are going.  Tricia and Janette both pull out their smartphones.  Janette goes to the NFL website while Tricia goes the yafootballdb.me website.  Within a few seconds Tricia has found the name of the stadium and is able to easily look up directions based on the name with her phone.  Meanwhile, Janette is still trying to navigate the NFL website to find the information needed.  
###### Case #3
Jordan is doing some preliminary research for his upcoming fantasy football draft.  There is an abundance of information regarding players' statistics out in the world, but for his preliminary research, Jordan does not want to have to filter through everything he finds to find a few basic facts about different players and teams.  He uses yafootballdb.me  to find team rosters to remind him of players that may be flying under the radar and looks at player pages to find height, weight, and position information.  He also visits each division's page to find out which teams have been the most recent division winners so that he may then scout those teams for players to draft.  With this research using yafootballdb.me Jordan is ahead of everyone else in his fantasy football league. 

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


#### Populating the Database


#### Building Tests for Models
For now, we had summarised all of the necessary tests, basically three models with their corresponding attribute, to one file “test.py”. Of course we will expand it later on in the future.

In `test.py`, I organized the test cases based on Django style:
First we import all the necessary modules such as `django.test.utils` for `setup_test_enviorment`, `django.core.urlresolvers` for `reverse`, `django.core.management` for `call_command`. THis section will reach the entire page if I include all the modules we need. 

Originally, we decide to perform the test cases based on the attributes from each models, for example, `test attribute 01 from Model 01, attribute 01 from Model 02 then attribute 01 Model 03`, but Django would create the entire object model with the given attributes, so why bother test attributes by attributes from each models, rather than test all of the attributes for each models at once.

For each model, rather than using the actual data with the given attributes found on the web. We create three dictionary with attributes of fake data for three fake models, such as 
`test_dict01 = {“Name”: [“Attr01”,”Attr02”,”Attr03”,...,”AttrN”]}`

then we construct a Player Object by calling `Player.objects.create`, with the parameter of 
`attr01 = “attr01”`
`attr02 = “attr02”`
`attr03 = “attr03”`
`…`
Since python can pre-assign parameters for the given function, therefore there is no need to worry about the misposition of parameters for the function.
In order to “fetch” the data from the given Player Model and return to a variable of `player`, we used `Player.object.get` with the parameter of one of the attributes assigned to the Player Object, so Django can return the given Model by matches the attributes for the corresponding Model.

Right now, `player` supposes have the Player Model with the desire attributes, therefore it’s eventually possible to test out the model, by just comparing its attributed with our expected one from the dictionary.

Inductively, Division model and Team model should have the same implementation for the test cases.
#### Using Apiary to Build API
######Setting up Apiary
To set things up, first go to https://apiary.io/ and log in with your GitHub account. Create a new API by giving it the name of your project and save it. It's a good idea to go to your account information and check your github information is correct before proceeding. Click on your github profile picture which should now be on the upper right corner and click on your username to view the information Apiary has collected from your github profile. 

Once that is in order, return to the github repository you wish your API to live in. Go to your Settings and then to Webhooks & Services. In the Services panel click on the drop-down menu and scroll down to Apiary. You will be asked for the name of your Apiary API and the branch you wish for it to synch with (the likely choice would be the master branch). Click the “Active” check box and then on the “Update Service” button to save your information.

Return to your Apiary API and go to your settings (the icon is at the top and resembles three parallel arrows). Scroll down to the bottom of the page and click on the repository you want to link to and finally on the “Go!” button. Once that is finished you can edit your API in either your local repository or in the Apiary site. Whenever you push changes to the master branch Apiary will automatically receive those changes, and converselly your master branch will be updated whenever you make chnages from the Apiary website and click on the “Save & commit” button while in the editor.

######Creating the API
The API was created with [Djano REST Framework](http://www.django-rest-framework.org/). The tutorial we followed can be found [here](http://www.django-rest-framework.org/tutorial/quickstart/#testing-our-api). We created Serializers in `serializers.py`, and updated `views.py` and `urls.py` with corresponding logic to display them. [Part 3](http://www.django-rest-framework.org/tutorial/3-class-based-views/) of the tutorial shows the final syntax we used in `views.py` in order to only allow GET requests.

Full Documentation of the API can be found on [Apiary](http://docs.yetanothernfldb.apiary.io/).
        
#### Setting Up Django
First verify that you have pip installed by typing “pip -V” into your terminal. If you do not have pip installed, then follow these instructions to set it up:

https://pip.pypa.io/en/latest/installing.html#install-pip

Now to set up Django for use with python3 you simply type “ sudo pip3 install Django” into your terminal and provide your administrator password when prompted. Finally, verify your installation by firing up the python3 shell and typing “import django” and “print(django.get_version())”.  

NOTE: A benefit of doing a pip installation is that pip will take care of things like uninstalling previous versions of django you may not be aware of before reinstalling the latest version. This means that if you wish to update django later, you can run the same installation method listed above.

For more details and other installation methods visit: 

https://docs.djangoproject.com/en/1.8/intro/install/

We followed this tutorial: https://docs.djangoproject.com/en/1.8/intro/tutorial01/ to set up the actual django application.

First, the project is created by running
`django-admin startproject mysite`
in the desired folder.

That creates a `mysite` folder that is populated with a few python files, along with a `manage.py` in the current folder.

To run the server use `python manage.py runserver`. If you've made changes to the server settings you'll need to precede that with a `$ python manage.py migrate`



#### Setting Up Rackspace
#### Using Bootstrap
Bootstrap is an open-source framework that can be used to easily provide web design.  By implementing Bootstrap in your front-end development, you are able to create beautiful web pages.
###### 1. Download Bootstrap  
To implement Bootstrap you will first need to go to http://getbootstrap.com/ and click on "Download Bootstrap".  By doing this, you will be getting the current version which is currently v3.3.5. You will have to unzip the file and place it in your project folder.
###### 2. Import the bootstrap.min.css file  
Set a path to the bootstrap.min.css file in your base HTML file so that Bootstrap CSS may be used.  This link may need to be changed once your site is hosted.
`<link href="dist/css/bootstrap.min.css" rel="stylesheet">`
###### 3. Select a Theme Template
Visit http://getbootstrap.com/getting-started/ .  
Pick an example template from the ones listed on this page.  
We selected http://getbootstrap.com/examples/starter-template/ .  
Once on the template page we inspected the element through Google Chrome or Firefox and copied the HTML code into our base HTML file.  
###### 4. Customize Template  
Used a file named general.css and import that into the base HTML file to customize the design on your pages.  This is used to override the default designs that Bootstrap has for fonts, containers, etc.  You can also customize the content of the pages to fit the needs of your website.  
  
#### Web Design
The home page of the website has a link to the About section as well as links to the Divisions, Players, and Teams pages.  
  
Each page, besides the home page, has a navigation bar that with links to the home page, divisions page, teams page, and players page.  
  
The divisions page has a table of divisions with five sortable attributes for each division.  These five attributes include conference, year founded, most recent champion, most division titles (team), most division titles (#).  The team names and division names are links to those pages.  There are currently 3 divisions listed.  To make the tables sortable can download the sorttable.js file from this address: http://www.kryogenix.org/code/browser/sorttable/sorttable.js .  Set a path in the HTML file to include this file so that you can use it to make the tables on your pages sortable.
  
The teams page has a table of teams with six sortable attributes for each team.  These six attributes are division, city, state, stadium, coach, and year established.  The team name and division name are links to those specific pages. There are currently three teams listed.  
  
The players page has a table of players with seven sortable attributes for each player.  These seven attributes include number, team, position, college, height, weight, and seasons played.  The player name and team name are links to those specific pages.  There are currently three players listed.  
  
Each individual player page has a photo, player number, team name, and a list of attributes for that player.  The team name is a link to that team's page.  The attributes include position, height, weight, seasons played, and college.  
  
On each individual team page there is a photo of the team logo and a list of attributes, which include, division, city, state, stadium, head coach, and year established.  The division name is a link to that division's page.  On the team page there is also a table with the team roster.  Each name on the roster is a link to that page.  
  
Each division's page has a list of attributes including conference, year founded, most recent champions, and most division titles.  There is also a list of the teams that are part of that division.  Each team name is a link to the team's page.
  