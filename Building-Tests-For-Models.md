Our tests are located in `yafootballdb/tests.py` and can be run with:

    python3 manage.py shell < tests

Originally, we decided to perform the tests based on the attributes from each model. For example, `test attribute 01 from Model 01, attribute 01 from Model 02 then attribute 01 Model 03`, but Django would create the entire object model with the given attributes.  It didn’t make sense to bother testing attributes one by one for each model rather than testing all of the attributes for each model at once.

For each model  we created three dictionaries with attributes of fake data for three fake models, such as:

    test_dict01 = {“Name”: [“Attr01”,”Attr02”,”Attr03”,...,”AttrN”]}

Then we construct a Player Object by calling `Player.objects.create`, with the parameters of
`attr01 = “attr01”`
`attr02 = “attr02”`
`attr03 = “attr03”`
`…`.


There’s no need to worry about ordering the attributes with Python’s pass-by-value function calls.
In order to “fetch” the data from the given Player Model and return to a variable of `player`, we used `Player.object.get` with the parameter of one of the attributes assigned to the Player Object.  This allows Django to return the given model by matching the attributes for the corresponding model.

Right now, `player` has the Player model with the desired attributes. Therefore it will be possible to test out the model by just comparing its attributes with our expected ones from the dictionary.

The same implementation can be used to test the Division and Team models.

To create unit tests for the individual models, we used our page's API.  We found a specific division, team, or player and looked them up with their IDs on our API page.   `yetanotherfootballdb.me/api/divisions/ID#`  
Same as above for teams and players.  
Then we wrote tests comparing the expected values of those  models and the actual values that were given.

***

Next: [Using Apiary to Build API](https://github.com/DavidBarron/cs373-idb/wiki/Using-Apiary-to-Build-API)
