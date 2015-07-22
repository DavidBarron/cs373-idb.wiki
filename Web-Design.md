#### Web Design
The home page of the website has a link to the About section as well as links to the Divisions, Players, and Teams pages.  
  
Each page, has a navigation bar with links to the home page, divisions page, teams page, players page, about page and a footer with links to home, about, and contact.  
  
The divisions page has a table of divisions with five sortable attributes for each division.  These five attributes include conference, year founded, most recent champion, most division titles (team), most division titles (#).  The team names and division names are links to those pages.  The table is set to display all eight divisions with no options to show more or a fewer number of divisions.  The table also has a search ability to narrow down to a specific division or attribute.

To make the tables sortable you can use these two scripts in your html:  
`http://cdn.datatables.net/1.10.2/js/jquery.dataTables.min.js`
`http://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js`   
These scripts also allow you to make the options of how many elements to display and pagination.
  
The teams page has a table of teams with six sortable attributes for each team.  These six attributes are division, city, state, stadium, coach, and year established.  The team name and division name are links to those specific pages. All of the 32 teams are currently listed, but only 10 are initially displayed.  This number can be changed with the dropdown menu. A user can also click through all the different pages of 10 elements each.  There is also a search option to narrow down to a specific attribute or team.
  
The players page has a table of players with seven sortable attributes for each player.  These seven attributes include number, team, position, college, height, weight, and seasons played.  The player name and team name are links to those specific pages.  There are currently approximately 3,000 players listed, but only 50 initially show up.  The number of elements shown can be changed with the dropdown menu as well, or a user could click through the different pages of 50 entries each.  The table also has a search ability, to narrow down to a specific attribute or player.  
  
Each individual player page has a photo, player number, team name, and a list of attributes for that player.  The team name is a link to that team's page.  The attributes include position, height, weight, seasons played, and college.  
  
On each individual team page there is a photo of the team logo and a list of attributes, which include, city, state, stadium, head coach, number of conference championships, number of Super Bowl championships and year established.  On the team page there is also a picture of the stadium, link to a map, and the team roster.  Each player on the roster is listed by name with a picture as a link to that player's page.  
  
Each division's page has a list of attributes including conference, year founded, most recent champions, and most division titles.  There is also a list of the teams that are part of that division.  Each team has a logo and name which are linked to the team's page.
    
***

Next: [Planning Poker] (https://github.com/DavidBarron/cs373-idb/wiki/Planning-Poker)