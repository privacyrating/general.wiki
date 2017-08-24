For our database we used MariaDB 10.0.29.

The following graphic shows the structure of the database and its tables.

![Database schematic](https://github.com/privacyrating/general/blob/master/presentation/img/Scheme_extended_3.png)

Every table name and primary key starts with an uppercase letter. If the name is containing more than one word, the words will be seperated by an underscore and starting with a lowercase letter. 
Ecxept for view tables, which containing "View" at the end of the name.

Since we have more than one clustering result in our database, the column _Clustering_id_ has been added to differentiate between them.

To create this database, you can use [this](https://github.com/privacyrating/general/blob/master/database/create.sql) SQL script or our [latest backup](https://github.com/privacyrating/general/blob/master/database/db_backup.tar.gz). If it fails, try to run it again. There could be some problems with charset and foreign keys which are solved at running it twice.

You need to install `php5-mysqlnd` instead of `php5-mysql` to use the webservice.

There is an incorrectly named field in the `App_in_cluster` table called *similarity*. It is actually used to store the scoring of badness of apps described [here](Scoring).

The table `Score` is used to store the values from our webpage described [here](Clustering#proofing-quality-of-clusters).
* `app_id`: App id
* `matching_app`: App to compare with
* `predicted`: boolean if our clustering things the apps are matching
* `estimate`: boolean if the user things the apps are matching

Counting apps within a custer solved with a stored procedure called `countAppsInCluster` wasn't a good idea. It isn't really performant. Solving this with a view could be much more faster.

In our scripts we use two db users. `putter` who is used to insert into the database and `getter` who can only read by virtue of security. You should change the user passwords.

```
-- Creating users
DROP USER 'putter'@'localhost';
CREATE USER 'putter'@'localhost'
    IDENTIFIED BY 'total_safety';
GRANT INSERT ON privacy_ranking.* TO 'putter'@'localhost';
GRANT UPDATE ON privacy_ranking.* TO 'putter'@'localhost';
GRANT DELETE ON privacy_ranking.* TO 'putter'@'localhost';
GRANT SELECT (App_id, Clustering_id, cluster_id) ON App_in_cluster TO putter@localhost;
GRANT EXECUTE ON FUNCTION countAppsInCluster TO getter@localhost;

DROP USER 'getter'@'localhost';
CREATE USER 'getter'@'localhost'
    IDENTIFIED BY 'total_safety';
GRANT SELECT ON privacy_ranking.* TO 'getter'@'localhost';
```

Usefull sources:
* https://dev.mysql.com/doc/refman/5.7/en/mysql-batch-commands.html
* https://wiki.ubuntuusers.de/MariaDB/
* https://mariadb.com/kb/en/the-mariadb-library/create-user/
* https://www.digitalocean.com/community/tutorials/how-to-secure-mysql-and-mariadb-databases-in-a-linux-vps
* https://mariadb.com/kb/en/mariadb/mysqldump/
* https://secure.php.net/manual/en/mysqli-stmt.get-result.php