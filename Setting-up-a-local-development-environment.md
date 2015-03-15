Introduction

This guide is intended to help new developers set up a development environment.
Installation
Install Apache, MySQL, and PHP

    MAMP for Mac
    WAMP for Windows
    LAMP for Linux 

Check out the Code

Follow the instructions on the source tab.
Import the Database

Create a MySQL database, called comrad.

Import the data from lib/utilities/test-data/comrad.sql into the local database you just created.
Set up admin.log

There is no logs/ directory or admin.log file checked into the code repository, and the code is not smart enough yet to create one.

For now, the file must be created manually:

$ cd comrad-dev/
$ mkdir logs
$ touch logs/admin.log

Note: Make sure the user that apache runs under can write to the logs/admin.log file.
Set up config.php

Copy the config.master.php file in lib/ and name it config.php.

$ cp lib/config.master.php lib/config.php
$ vi lib/config.php

Edit the newly copied config.php file and fill in the empty fields:

    Organization_Name can be anything. It's used in the title of the pages.
    Organization_Url can be anything. Mine is set to http://localhost.
    Admin_Url should be the fully qualified URL of the web app (i.e. http://localhost/comrad-dev/htdocs/comrad).
    Log_Admin should be the absolute path to the admin.log file (i.e. /Users/ericfreese/Sites/comrad-dev/logs/admin.log).
    The database section contains host and authentication information for the database created above.
    I don't want our keys (ReCaptcha, Amazon, etc.) to be publicly available, so send me an email (ericdfreese@gmail.com) and I'll send them over to you. 

Set up .htaccess

Copy the .htaccess.master file in htdocs/ and name it .htaccess.

$ cp htdocs/.htaccess.master htdocs/.htaccess
$ vi htdocs/.htaccess

Edit the newly copied .htaccess file and change the absolute paths mentioned to fit your directory structure and PHP installation directory.

# htdocs/.htaccess
php_value include_path ".:/web/lib:/usr/share/php"

Mine looks like this:

# htdocs/.htaccess
php_value include_path ".:/Users/ericfreese/Sites/comrad-dev/lib:/Applications/MAMP/bin/php5/lib/php"

The contents of the php/ directory should look something like this:

$ ls -l /Applications/MAMP/bin/php5/lib/php
drwxrwxr-x@  3 ericfreese  admin    102 Sep  4  2009 Archive
drwxrwxr-x@  3 ericfreese  admin    102 Sep  4  2009 Console
drwxrwxr-x@  3 ericfreese  admin    102 Sep  4  2009 OS
drwxrwxr-x@ 32 ericfreese  admin   1088 Sep  4  2009 PEAR
-rw-rw-r--@  1 ericfreese  admin  35783 Sep  4  2009 PEAR.php
drwxrwxr-x@  4 ericfreese  admin    136 Sep  4  2009 Structures
-rw-rw-r--@  1 ericfreese  admin  19970 Sep  4  2009 System.php
drwxrwxr-x@  3 ericfreese  admin    102 Sep  4  2009 XML
drwxrwxr-x@ 13 ericfreese  admin    442 Sep  4  2009 build
drwxrwxr-x@  4 ericfreese  admin    136 Sep  4  2009 data
drwxrwxr-x@  6 ericfreese  admin    204 Sep  4  2009 doc
drwxrwxr-x@  3 ericfreese  admin    102 Sep  4  2009 extensions
-rw-rw-r--@  1 ericfreese  admin  14768 Sep  4  2009 pearcmd.php
-rw-rw-r--@  1 ericfreese  admin    970 Sep  4  2009 peclcmd.php
drwxrwxr-x@  4 ericfreese  admin    136 Sep  4  2009 test

Troubleshooting

If you're include_path is not being correctly set, you will see an error like this:

Warning: require_once(initialize.php) [function.require-once]: failed to open stream: No such file or directory in /path/to/comrad-dev/htdocs/comrad/index.php on line 3

Fatal error: require_once() [function.require]: Failed opening required 'initialize.php' (include_path='.:/path/to/lib/php') in /path/to/comrad-dev/htdocs/comrad/index.php on line 3

Make sure that the AllowOverride directive in your Apache httpd.conf is set accordingly, and restart Apache.

#
# AllowOverride controls what directives may be placed in .htaccess files.
# It can be "All", "None", or any combination of the keywords:
#   Options FileInfo AuthConfig Limit
#
AllowOverride All

If you are having trouble with short tags (i.e. <?= ... ?>), you will need to turn on support for short tags. Add this line to the bottom of your .htaccess file.

php_value short_open_tag "1"

Logging In

Importing the test-data will insert one user account.

    Username: root
    Password: kgnu88.5 