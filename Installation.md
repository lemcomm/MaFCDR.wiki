Might & Fealty was designed to run on a Debian Server using Apache2, PHP5, Python, Tilecache, and PostgreSQL, with additional installations of a QGIS Server, Graphviz, and the libraries required to connect them all to each other. Installation on other OS's may be doable (Ubuntu, for instance), but are not officially supported. This installation guide will assume you're loading everything on to a freshly installed copy of Debian 8, and logged in as a user with sudo privileges.

## Minimum System Requirements (Lowest Known Functional Configuration)
Debian 8
1 CPU.
1GB RAM.


## Part 1 - Installing Supporting Software
apt-get install Apache2  
apt-get install php5  
apt-get install python-flup  
apt-get install python-paste  

## part 2 - Configuring Supporting Software
M&F is setup to run in basically any operating environment, but it works best if PHP is given access to sufficient quantities of RAM and allowed atleast a thousand variables for apache users. More RAM lets the turn processing happen faster and in fewer database actions, while more variables allows users to field more soldiers.

## Part 3 - Downloading and Installing M&F
First, you need to download the master repository to a directory and unpack it. Other branches or forks may not be functional or at all working. We're going to assume /var/www/maf/ as the directory.

Second, download PHP Composer to that directory and to /var/www/maf/src/Calitarus/MessagingBundle. Yes, we know you should only need to do it once, but we've not fully integrated the MessagingBundle just yet.

Highly W.i.P.

Run the following commands in order, from the

php composer.phar install
php app/console assets:install
php app/console doctrine:generate:entities BM2 --no-backup
php app/console doctrine:generate:entities Calitarus --no-backup
php app/console doctrine:schema:create

## Part 4 - Initializing the Game World
WiP