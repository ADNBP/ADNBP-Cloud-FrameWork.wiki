## CloudSQL to connect with mysql databases

## config/config.php
To define the connection properties with the database use the following config-vars:
>
    // Database configuration
    // https://console.developers.google.com/project/{project-id}/sql/instances/{database-id}/overview
    $this->setConf("dbUser",'{your user of connection}');
    $this->setConf("dbPassword",'{your password}');
    $this->setConf("dbName",'{your database}');
    if($this->is('development')) {
        // Connection by IP. Could be local or you can activate an external IP in Google Cloud SQL
        $this->setConf("dbServer",'{IP}');
    } else {
        // Connection by Socket. Google CloudSQL only admits sockets
        $this->setConf("dbSocket","/cloudsql/{project-id}:{database-id}"); // sockets in GoogleCloud
    }
## php code:

>
    $this->loadClass("db/CloudSQL");
    $db = new CloudSQL();
    if($db->connect()) {
        // .. Your code
    } else {
       echo $db->getError();
    } 

## Get simple query
To run a query use `$db->getDataFromQuery({query ... %s..},[(array){values}]);` where the %s will be replaced securely by the values in the array (number of values has to match with number of %s in the query).

>
    $db->getDataFromQuery("SELECT * FROM Users WHERE ID=%s",array(2));

## Row limits and pagination
When you run a query you can establish the rows limit returned (default:10.000) and to specify the page you want to receive (0 by default). Lets see some code examples:

>
    $db->setLimit({int}); // says max num rows in a query
    $tot = $db->getLimit({int}); // says max num rows in a query
    $db->


