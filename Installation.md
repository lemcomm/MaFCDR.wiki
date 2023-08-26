Might & Fealty was designed to run on a Debian Server using Apache2, PHP5, Python, Tilecache, and PostgreSQL, with additional installations of a QGIS Server, Graphviz, and the libraries required to connect them all to each other. Installation on other OS's may be doable (Ubuntu, for instance), but are not officially supported. This installation guide will assume you're loading everything on to a freshly installed copy of Debian 8, and logged in as a user with sudo privileges.

## Minimum System Requirements (Lowest Known Functional Configuration)
* Debian 8  
* A CPU -- This mostly determines how fast the game turns will process. Faster is better. More cores will only assist the users (as their sessions can be on other cores, but the game turns will not.)
* 4 GB RAM -- This is a guess mostly, but apache will load the entire game and database to memory. The game is a few dozen megabytes, but the database is several hundred.
* HDD with atleast 1GB of free space. -- This is mostly to allow space for the statistics logging, which will in time take upt he bulk of your database--stats and messages anyways.

## Part 1 - Installing Supporting Software
Bare essentials to get this running.

`sudo apt-get install Apache2`    
`sudo apt-get install php7` -- Versions 7.0, 7.1, and 7.2 are supported. Anything higher breaks Symfony. ReMaF supports PHP8+.  
`sudo apt-get install php-dom`  
`sudo apt-get install postgresql-9.5` -- You could, probably run this game using MySQL, but you'll need to figure out what GIS extension it uses and replace the line below with with the appropriate package.  
`sudo apt-get install postgis`  
`sudo apt-get install php-pgsql`  

## Part 1.1 - If you want your own map server ##
If you just want to code, the game will automatically point itself at the live game's QGIS server, so you won't need these. If you're feeling adventurous though, you can setup your own.

`sudo apt-get install python-flup`*  
`sudo apt-get install python-paste`*  
`sudo apt-get install qgis-server`*  

## Part 2 - Configuring Supporting Software
M&F is setup to run in basically any operating environment, but it works best if PHP is given access to sufficient quantities of RAM and allowed atleast a thousand variables for apache users (this allows users to manage sufficient numbers of soldiers--we're working on making soldiers more user friendly, so this may change).

More RAM lets the turn processing happen faster and in fewer database actions, while more variables allows users to field more soldiers.

If you're using a local database, you'll also want to setup PostgreSQL to have a user and database for M&F. We recommend calling them both "maf", as it keeps things simpler. You could skip on giving  This can be done pretty simply just by using the following commands:

`sudo su postgres`  
`psql`  
`CREATE ROLE maf LOGIN CREATEDB PASSWORD 'yourpasswordhere'`  
`\q`  
`exit`

And yes, you should change that to a password you'll remember--you'll need it later.

## Part 3 - Downloading and Installing M&F

First, you need to download the [master repository](https://github.com/MaFCDT/MaFCDR/tree/master) to a directory and unpack it. Other branches or forks may not be functional or at all working. We're going to assume /var/www/maf/ as the directory for the purposes of this install.

Second, download [PHP Composer](https://getcomposer.org/download/) to /var/www/maf/.

Now, we tell composer to install the game!  

`php composer.phar install`

Hopefully, that will run error-free. If it does encounter errors, well, contact one of us and we'll help you through it. If all goes well, it'll be prompting you for some information, which we'll explain below what your options are for each:

>database_driver: pdo_pgsql -- The database driver used to access the database. If you're using PostgreSQL, then it's pdo_pgsql.  
>database_host: 127.0.0.1 -- Host IP of the database. Yes, you could host your SQL server elsewhere. If it's on the same machine, which we recommend, then either LOCALHOST or 127.0.0.1 is fine for this. If it's elsewhere, enter the IP of that machine.  
>database_port: 5432 - Port used to access the database. If it's local, this is 5432, unless you've messed with configs somewhere in your postgres install. If it's remote, probably 5433.  
>database_name: maf - Name of the database to access that will store your game data.  
>database_user: root - Name of the database user to use to access above database. This should not be root. We recommend 'maf'.
>database_password: something - The password for the above user. You should've set this up when you created the database and user earlier.

>mailer_transport:  smtp - Options are: none, smtp, or sendmail. M&F itself uses sendmail, which means that things are sent immediately by the local machine, rather than put into a spool for sending local or elsewhere. You can use whatever you like though. Even google, for this, if you like.  
>mailer_host:       ~ - hostname or IP of your mailer host.  
>mailer_port:       25 - Depends on your host. If "sendmail" above, leave this empty.  
>mailer_authmode:   login - Depends on your host. If "sendmail" above, leave this empty.  
>mailer_encryption: null - Depends on your host. If "sendmail" above, set to null.  
>mailer_user:       ~ - Depends on your host.  
>mailer_password:   ~ - Depends on your host. If "sendmail" above, set to null.  
>mailer_disable:    false - Master switch for sending mails or not. If set to true, game will not generate emails to be sent. Set to true for development environments where you aren't testing the mailer settings.

>locale:            en - language locale.
>secret: ThisTokenIsNotSoSecretChangeIt - Make it random, long, and something you'll never remember. And yes, you should totally change it from the default.

## Part 4 - Initializing the Game World
At this point, its best to test your configuration. The easiest way to do this, if you're installing it locally, is to navigate to the maf directory and have PHP start a server up, then navigate to 127.0.0.1:8000 in the machine's browser and see if the homepage will load.

`cd /var/www/maf/`  
`php app/console server:start`

If you get no CSS (no style information), run the following command from that directory:

`php app/console assets:install`

Assuming you now have style, you can run the following commands to build the entity data.

`php app/console doctrine:generate:entities BM2 --no-backup`  
`php app/console doctrine:generate:entities Calitarus --no-backup`

Assuming that didn't error out (it shouldn't), you'll need to either import a database or start a new one. Ideally, you'll be able to get a starter database you can import from someone on the M&F dev team that has the basics to start the game. If you're feeling adventurous though, you can start your own and connect it to your own GIS server (or just reuse our map, I guess, with different settlement info).

>Info on creating a DB goes here.

At this point, you should have a user account to log in with. Go ahead and click login on the M&F landing page, fill out the boxes, and press submit. If you get a blank page going nowhere, restart your machine. This means PHP isn't loading the PDO drivers correctly.

Now, depending on which repository or fork you've downloaded, or when we generated the most recent development database, you'll need to make sure it's all in sync. So let's check that now:

`php app/console doctrine:schema:update --dump-sql`

Normally, that will generate the following 13 lines:

> ALTER TABLE poi ALTER geom TYPE geometry(Polygon);
> ALTER TABLE cliff ALTER path TYPE geometry(LineString);
> ALTER TABLE ship ALTER location TYPE geometry(Point);
> ALTER TABLE battle ALTER location TYPE geometry(Point);
> ALTER TABLE playercharacter ALTER location TYPE geometry(Point);
> ALTER TABLE playercharacter ALTER travel TYPE geometry(LineString);
> ALTER TABLE geofeature ALTER location TYPE geometry(Point);
> ALTER TABLE battlereport ALTER location TYPE geometry(Point);
> ALTER TABLE river ALTER course TYPE geometry(LineString);
> ALTER TABLE road ALTER path TYPE geometry(LineString);
> ALTER TABLE geodata ALTER center TYPE geometry(Point);
> ALTER TABLE geodata ALTER poly TYPE geometry(Polygon);
> ALTER TABLE dungeonmonstertype ALTER class TYPE TEXT;

If it generates anything more than that, your database is out of sync with the game code. Run the following command:

`php app/console doctrine:schema:update --force`

It should return something like: 

> Updating database schema...
> Database schema updated successfully! "14" queries were executed

At this point, you should be able to select a character to play, and the game should be fully functional.