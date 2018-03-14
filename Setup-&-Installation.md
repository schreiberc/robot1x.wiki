## Download Finglonger
[Click here](http://finglonger.io) to download the latest version of finglonger.

Unzip it and place the finglonger folder inside your projects root. You can rename the folder to whatever you like. But in this demo we will be referencing it as /finglonger/.


***


## Database Setup
This step will vary depending on how your environment is setup. You will require a server that has access to phpMyAdmin to follow along.

Create a new database.

Hostgator has a helpful video on how to setup a database in cpanel.[Click here to watch](https://www.youtube.com/watch?v=YR90Zj5y9Y8)

If your using MAMP you can create a database by clicking new at the top left.

Once you have a database, save your username, database name & password in a safe place. You will need them later.


***


## Running the Setup Page
Navigate to where you installed finglonger in your browser. You should be redirect to the finglonger setup page (/setup).

Enter your database details you took note of earlier and enter the login information you'd like to use to access the MOM panel.

Click Install.

Once the setup has completed you will be redirect to the mom login page.


***


## Moving your install or changing databases
If you happen to move your install or just want to link to a new database (perhaps once you've placed this on a live server) you will need to update your database credentials.

If you've used WordPress this is very similar to the wp-config.php file.

The config file can be found inside your finglonger directory at /service/finglonger/Setup/db_config.php

Replace the content here with your new database credentials.