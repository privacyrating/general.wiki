For our database we used MariaDB 10.0.29.

The following graphic shows the structure of the database and its tables.

![Database schematic](https://github.com/privacyrating/general/blob/master/presentation/img/Scheme_extended_3.png)

Every table name and primary key starts with an uppercase letter. If the name is containing more than one word, the words will be seperated by an underscore and starting with a lowercase letter. 
Ecxept for view tables, which containing "View" at the end of the name.

Since we have more than one clustering result in our database, the column _Clustering_id_ has been added to differentiate between them.

To create this database, you can use [this](https://github.com/privacyrating/general/blob/master/database/create.sql) SQL script or our latest backup.

You need to install `php5-mysqlnd` instead of `php5-mysql` to use the webservice.

Usefull sources:
* https://wiki.ubuntuusers.de/MariaDB/
* https://www.digitalocean.com/community/tutorials/how-to-secure-mysql-and-mariadb-databases-in-a-linux-vps
* https://mariadb.com/kb/en/mariadb/mysqldump/
* https://secure.php.net/manual/en/mysqli-stmt.get-result.php