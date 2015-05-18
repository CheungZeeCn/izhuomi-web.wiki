Welcome to the izhuomi-web wiki!

-----------------------------
- Environment Configuration -
-----------------------------
Tools:  mysql, redis, php, apache 

1. Install Web-development tools: Mysql, Apache and PHP
   - Apache2 

             sudo apt-get install apache2

   - PHP5

         sudo apt-get install php5

         sudo apt-get install libapache2-mod-php5                # link php to apache

   - Mysql

         sudo apt-get install mysql-server

         sudo apt-get install libapache2-mod-auth-mysql          # link mysql to apache

         sudo apt-get install php5-mysql                         # link mysql to php

   - restart Apache

         sudo /etc/init.d/apache2 restart

2. Clone izhuomi-web project

   - git clone https://github.com/CheungZeeCn/izhuomi-web.git

3. Activate the rewrite function of Apache

   - a2enmod rewrite 

   - Change ** 【Override None】** to **【Over All】** of **/var/www** in FILE **/etc/apache2/apache2.conf**

   - sudo /etc/init.d/apache2 restart           # restart Apache

4. Change the Apache User

   - Change 【User】 from ${APACHE_RUN_USER} to 【the user of izhuomi-web project】

5. Import database

   - source iz.sql

   - create database User

     grants 4 users:  iz_r@localhost, iz_w@localhost, iz_r@127.0.0.1, iz_w@127.0.0.1

6. Load izhuomi-data