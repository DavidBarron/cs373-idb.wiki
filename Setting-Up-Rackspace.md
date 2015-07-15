We used [this](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/50) tutorial to set up our Rackspace server.

###Creating A Server
First create an account on developer.rackspace.com [here](developer.rackspace.com/signup/). Go to [mycloud.rackspace.com](mycloud.rackspace.com) and click the `Create Server` button. For the Image select `Linux > Ubuntu > 14.04 LTS (Trusty Tahr) (PVHVM)`.

In the Advanced Options select `Manage SSH Keys`


###Running The Server

To get the server running screen into an alternate window, then run the server:

    >screen
    >sudo ufw allow 80
    >sudo python3 manage.py runserver 0.0.0.0:80
***

Next: [Using Bootstrap](https://github.com/DavidBarron/cs373-idb/wiki/Using-Bootstrap)