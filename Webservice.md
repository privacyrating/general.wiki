# Description

The task of the webservice is to access the [database](https://github.com/privacyrating/general/wiki/Database) and process the data for use in the "Privacy Ranking" Application.

# Resources

To create the Webservice we used [php](http://php.net/) and the [Slim Framework](https://www.slimframework.com/). To connect us to the outside we used [nginx](https://nginx.org/en/)

# Preparations
First of all we needed to install Slim, to do this we used [Composer](https://getcomposer.org/). Because our server runs on the server of the RheinMain University of Applied Sciences we werent able to download slim directly to the server but had to download it to an other pc first and move it to the server. After slim was installed it was necessary to configurate the nginx. Like setting the root folder and stuff, but most importantly we needed to create rewrite rules so slim can handle the routing of requests.

# Code 
In the php file we start with a couple of imports, then we create the $app object that is the start of the slim 'magic'.
The $app object receives the database name, location and login data as parameters. Every call to the server that has no coresponding *.php or *.html file will get handled by the app object.

The next step is to prepare database access if we need it cause we dont want to be logged in to the database all the time.
This is done by using the Slim container and let it use [PDO](http://php.net/manual/de/book.pdo.php) to build up the connection to the database when called.

I'll explain what happens at a call with the example of http://privacyranking.cs.hs-rm.de/perm/com.tinder

``` 
 $app->get('/perm/[{id}]', function ($request, $response, $args) {

    try
    {

        $sth = $this->db->prepare("SELECT name, Permission_id, weight  FROM Apps NATURAL JOIN App_permissions NATURAL JOIN Permissions  WHERE App_id=:id");

        $sth->bindParam("id",$args['id']);

        $sth->execute();

        $category = $sth->fetchAll();


        if($category) {
            return $this->response->withJson($category, 200);

        } else {
            throw new PDOException('"No Permissions needed."');
        }

    } catch(PDOException $e) {
          echo '[{"name":'. $e->getMessage() .'}]';
    }
});
 '''
  

If someone calls this nginx has no coresponding php or html file so he sends it to the slim file, because we confugired it to do so. Slim checks if there is a route for server/perm/com.tinder and finds the upper code so it gets executed. The whole function is enclosed by a try/catch block in case there is something wrong with the database connection. At first a SELECT statement is prepared. This can be any select Statement in the databases language so the only difference between calls is the SELECT statement. Next the parameter in this case 'id' gets bound with the given App_id in this case 'com.tinder' this helps to prevent SQL-injections. When the parameter is bound the statement is executed and the result is requested into $category. If there is an recieved answer is is packed into json format and displayed on the site.
The answer for http://privacyranking.cs.hs-rm.de/perm/com.tinder looks like this

```
[{"name":"In-App-K\u00e4ufe","Permission_id":"0","weight":"0.1"},{"name":"Ger\u00e4te- & App-Verlauf","Permission_id":"1","weight":"0.7"},{"name":"Standord","Permission_id":"6","weight":"1"},{"name":"Telefon","Permission_id":"8","weight":"0.7"},{"name":"Fotos\/Medien\/Dateien","Permission_id":"9","weight":"0.1"},{"name":"Speicher","Permission_id":"10","weight":"0.1"},{"name":"Wlan-Verbindungsinformationen","Permission_id":"13","weight":"0.1"},{"name":"Ger\u00e4te-ID & Anrufinformationen","Permission_id":"14","weight":"0.9"},{"name":"Netzwerkverbindungen abrufen","Permission_id":"1001","weight":"0.2"},{"name":"mit Bluetooth-Ger\u00e4ten koppeln","Permission_id":"1004","weight":"0.1"},{"name":"Zugriff auf alle Netzwerke","Permission_id":"1017","weight":"0.2"},{"name":"Vibrationsalarm steuern","Permission_id":"1031","weight":"0"},{"name":"Ruhezustand deaktivieren","Permission_id":"1032","weight":"0"},{"name":"Google-Servicekonfiguration lesen","Permission_id":"1041","weight":"0.7"},{"name":"Daten aus dem Internet abrufen","Permission_id":"1067","weight":"0.3"}]
```
 We use JSON because there are many existing functions that can work with JSON server side as well as in the app developement.

# Links
A good place to check out is the [swagger documentation of the webservice](http://privacyranking.cs.hs-rm.de/)
where you can check out all the functions and test them. If you want to learn more about Slim be sure to check them out [Slim Guide](https://www.slimframework.com/docs/tutorial/first-app.html)

