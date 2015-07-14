#### Building Tests for Models
We have summarized all of the necessary tests.  Basically there are three models with their corresponding attributes in one file “test.py”.

In `test.py`, we organized the test cases based on Django style:
First we imported all the necessary modules such as `django.test.utils` for `setup_test_enviorment`, `django.core.urlresolvers` for `reverse`, `django.core.management` for `call_command` and others.

Originally, we decided to perform the test cases based on the attributes from each model. For example, `test attribute 01 from Model 01, attribute 01 from Model 02 then attribute 01 Model 03`, but Django would create the entire object model with the given attributes.  If this is the case, why bother testing attributes one by one for each model rather than testing all of the attributes for each model at once.

For each model, instead of using the actual data with the given attributes found on the web, we created three dictionaries with attributes of fake data for three fake models, such as 
`test_dict01 = {“Name”: [“Attr01”,”Attr02”,”Attr03”,...,”AttrN”]}`.

Then we constructe a Player Object by calling `Player.objects.create`, with the parameters of 
`attr01 = “attr01”`
`attr02 = “attr02”`
`attr03 = “attr03”`
`…`
Since python can pre-assign parameters for the given function, there is no need to worry about the position of parameters for the function.
In order to “fetch” the data from the given Player Model and return to a variable of `player`, we used `Player.object.get` with the parameter of one of the attributes assigned to the Player Object.  We did this so Django can return the given model by matching the attributes for the corresponding model.

Right now, `player` has the Player Model with the desired attributes. Therefore it will be possible to test out the model by just comparing its attributes with our expected ones from the dictionary.

Division model and Team model should have the same implementation for the test cases.

***

Next: [Using Apiary to Build API](https://github.com/DavidBarron/cs373-idb/wiki/Using-Apiary-to-Build-API)