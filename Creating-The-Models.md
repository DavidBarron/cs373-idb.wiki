We followed [this](https://docs.djangoproject.com/en/1.8/intro/tutorial01/#creating-models) tutorial to create the models.

Following the standard Django structure, our models are in `models.py` in our app’s folder. We made one model for each kind of dynamic page that we wanted our website to have, three in total: Division, Team, and Player. Each model is stored in a class with its attributes stored as local variables. The attributes are the different categories of information that we collected for each Division, Team, and Player.

Note that only Teams have a Division attribute and only Players have a Team attribute and not vice-versa. This is because upon creation of the actual objects of that model, the object being referenced (a particular Division during the creation of a Team) already needs to exist, so having models that point back at each other isn’t possible with our implementation.

***

Next [Creating And Populating the Database](https://github.com/DavidBarron/cs373-idb/wiki/Creating-and-Populating-the-Database)


