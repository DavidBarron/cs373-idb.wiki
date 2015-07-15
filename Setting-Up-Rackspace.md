We used [this](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/50) tutorial to set up our Rackspace server.

###Creating A Server
First create an account on developer.rackspace.com [here](developer.rackspace.com/signup/). Go to [mycloud.rackspace.com](mycloud.rackspace.com) and click the `Create Server` button. For the Image select `Linux > Ubuntu > 14.04 LTS (Trusty Tahr) (PVHVM)`.

In the Advanced Options select `Manage SSH Keys`. [This](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) tutorial outlines how we set up public/private keys.

On your local machine create a pair of RSA keys:

    >ssh-keygen -t rsa

Copy the keys onto rackspace, then create the server. You can now log into the server with:

    >ssh -i .ssh/id_rsa root@my.server.ipv4.address

Run secure.sh in order to prevent log-ins to the server without RSA keys and a password. In this sequence you will create a non-root user.

    >wget https://raw.githubusercontent.com/everett-toews/rackspace-developer-doubleplusgood/gh-pages/scripts/secure.sh
    >chmod u+x secure.sh
    >./secure.sh

Log back into the server with your non-root user:

    >ssh -i .ssh/id_rsa NON_ROOT_USER@my.server.ipv4.address

Send the public key to the server with:

    >ssh-copy-id user@123.45.56.78

###Running The Server
First, you'll need to install all the tools needed to run the server. You'll want to do this in a virtual environment.

    >sudo apt-get -y install git python-pip python-virtualenv
    >virtualenv my-venv
    >source my-venv/bin/activate

Download all the modules needed for the server to run:

    >pip install Django
    >pip install 

Next, you'll need to create and populate the database on the server. Instructions for doing so can be found [here](https://github.com/DavidBarron/cs373-idb/wiki/Creating-and-Populating-the-Database)

To get the server running screen into an alternate window, then run the server. This is necessary to prevent the server from turning off when your terminal window times out, or is closed.

    >screen
    >sudo ufw allow 80
    >sudo python3 manage.py runserver 0.0.0.0:80
***

Next: [Using Bootstrap](https://github.com/DavidBarron/cs373-idb/wiki/Using-Bootstrap)