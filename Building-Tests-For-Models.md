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
