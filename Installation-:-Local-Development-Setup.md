# Setup & Requirements

For Local Development Setup

Requirements:
1. PHP 5.6.32 or Higher
2. MySQL 5.6 to Higher or MariaDB 10.* to Higher
3. Composer
4. NodeJS 6.11.1 _(needed by PHP composer)_

Tools:
1. IDE (preferred Visual Studio Code, Netbeans or Sublime).
* https://netbeans.org/
* https://code.visualstudio.com/
* https://www.sublimetext.com/

2. Database Viewer
* https://www.mysql.com/products/workbench/ - MySQL Workbench
* https://www.webyog.com/ - SQLyog
* https://www.heidisql.com/ - HeidiSQL

3. Postman Client 
* https://www.getpostman.com/

4. GIT
* https://git-scm.com/downloads
* https://www.gitkraken.com/
* https://desktop.github.com/

# Installation

1. Set your local environment.
* Download and install **XAMPP** https://www.apachefriends.org/download.html, (please use either 7.1.30 / PHP 7.1.30 or 5.6.32)
https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.1.20/
https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.32/

Follow the installation wizard.

2. Install **GIT** https://git-scm.com/downloads, follow the installation wizard

3. Install **Composer** 
https://getcomposer.org/
https://getcomposer.org/doc/00-intro.md

4. Configure your virtual host 
* open your host and edit your hostfile, It is located in this path _"C:\Windows\System32\drivers\etc\hosts"_
Mapped your localhost to your test domain

`# Copyright (c) 1993-2009 Microsoft Corp.`
`#`
`# This is a sample HOSTS file used by Microsoft TCP/IP for Windows.`
`#`
`# This file contains the mappings of IP addresses to host names. Each`
`# entry should be kept on an individual line. The IP address should`
`# be placed in the first column followed by the corresponding host name.`
`# The IP address and the host name should be separated by at least one`
`# space.`
`#`
`# Additionally, comments (such as these) may be inserted on individual`
`# lines or following the machine name denoted by a '#' symbol.`
`#`
`# For example:`
`#`
`#      102.54.94.97     rhino.acme.com          # source server`
`#       38.25.63.10     x.acme.com              # x client host`

`# localhost name resolution is handled within DNS itself.`
`#	127.0.0.1       localhost`
`#	::1             localhost`

`127.0.0.1       localhost`
`127.0.0.1       parking-services.latest`

Create a virtual host go to this file and update it _"C:\www\apache\conf\extra\httpd-vhosts.conf"_
`<VirtualHost *:80>`
	`ServerAdmin ericson.padol@gmail.com`
    `DocumentRoot "C:/www/htdocs/parking-service/public"`
    `ServerName parking-service.latest`
    `ErrorLog "logs/parking-service.com-error.log"`
    `CustomLog "logs/parking-service.com-access.log" common`
`</VirtualHost>`

5. Open git bash and add an SSH keys on your GitHub account. 
Follow the procedure on this link, https://help.github.com/en/articles/connecting-to-github-with-ssh


6. Open git bash and clone the repository 
`git clone git@github.com:ericsonpadol/parking-service.git`

7. Go to the project folder and run this command
`composer install`
_It will install all project dependencies._

8. After successful installation, Run your Apache web host and mysql database, also run this command to generate an application key.

`php artisan key:generate`

Copy the key and paste it on your **.env** file.
Update this parameter `APP_KEY=`

9. After successful startup, Setup your database by running this command.
`php artisan migrate`

**NOTE: Please make sure you created a database and it is setup on the environment variable.**

10. After a successful database migration, you can run the seeders to populate the db with mock data.
`php artisan db:seed`

11. You can now access your local setup. Using the domain you provided on your host file.

12. Try to access the health check to see if your application is working
**http://parking-service.latest/app.info**