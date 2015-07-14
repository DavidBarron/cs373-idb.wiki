#### Using Apiary to Build API
######Setting up Apiary
To set things up, first go to https://apiary.io/ and log in with your GitHub account. Create a new API by giving it the name of your project and save it. It's a good idea to go to your account information and check your github information is correct before proceeding. Click on your github profile picture which should now be on the upper right corner and click on your username to view the information Apiary has collected from your github profile. 

Once that is in order, return to the github repository you wish your API to live in. Go to your Settings and then to Webhooks & Services. In the Services panel click on the drop-down menu and scroll down to Apiary. You will be asked for the name of your Apiary API and the branch you wish for it to sync with (the likely choice would be the master branch). Click the “Active” check box and then on the “Update Service” button to save your information.

Return to your Apiary API and go to your settings (the icon is at the top and resembles three parallel arrows). Scroll down to the bottom of the page and click on the repository you want to link to and finally on the “Go!” button. Once that is finished you can edit your API in either your local repository or in the Apiary site. Whenever you push changes to the master branch Apiary will automatically receive those changes, and conversely your master branch will be updated whenever you make changes from the Apiary website and click on the “Save & commit” button while in the editor.

######Creating the API
The API was created with [Djano REST Framework](http://www.django-rest-framework.org/). The tutorial we followed can be found [here](http://www.django-rest-framework.org/tutorial/quickstart/#testing-our-api). We created Serializers in `serializers.py`, and updated `views.py` and `urls.py` with corresponding logic to display them. [Part 3](http://www.django-rest-framework.org/tutorial/3-class-based-views/) of the tutorial shows the final syntax we used in `views.py` in order to only allow GET requests.

Full Documentation of the API can be found on [Apiary](http://docs.yetanotherfootballdb.apiary.io/).

***

Next: [Setting Up Django](https://github.com/DavidBarron/cs373-idb/wiki/Setting-Up-Django)