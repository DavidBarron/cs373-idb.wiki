####Creating The Models
The initial models were created based on the information we wish to collect (discussed in the Models section above) and by following this tutorial: https://apiary.io/blueprint

In order to connect the desired data to our code, specifically for Django, here’s how we setup the entire procedure:  
We have three classes of models (Division, Team, and Player).  There are local variables inside each model which are the attributes.  In order to provide data for each attribute we have to use “models”, imported from django.db, to assign each variable to the object. Each model has different types of fields, to suit the different types of data we want to collect.  For example, there is CharField, which is basically for regular Strings to display attributes such as name, position, or even height (has special “ ‘ “ for inches.), ForeignKey is used for looking up the name of the team for a player in the map we created. Since we have same attribute for the team, it would be more convenient to lookup the entire object, instead of the string. So, that is how we initialized each model. Each different model should have the same type of implementation.     

***

Next [Creating And Populating the Database](https://github.com/DavidBarron/cs373-idb/wiki/Creating-and-Populating-the-Database)
