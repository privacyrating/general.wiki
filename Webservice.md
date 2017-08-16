# Description

The task of the webservice is to access the database and process the data for use in the "Privacy Ranking" Application.

# Resources

To create the Webservice we used [php](http://php.net/) and the [Slim Framework](https://www.slimframework.com/). To connect us to the outside we used [nginx](https://nginx.org/en/)

# Preperations
First of all we needed to install Slim, to do this we used [Composer](https://getcomposer.org/). Because our server runs on the server of the RheinMain University of Applied Sciences we werent able to download slim directly to the server but had to download it to an other pc first and move it to the server. After slim was installed it was necessary to configurate the nginx. Like setting the root folder and stuff, but most importantly we needed to create rewrite rules so slim can handle the routing of requests. 