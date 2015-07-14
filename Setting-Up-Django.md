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

***

Next: [Setting Up Rackspace](https://github.com/DavidBarron/cs373-idb/wiki/Setting-Up-Rackspace)