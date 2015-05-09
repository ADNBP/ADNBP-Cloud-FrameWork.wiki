## CloudSQL to connect with mysql databases
To start follow the basic code:
>
    $this->loadClass("db/CloudSQL");
    $db = new CloudSQL();
    if($db->connect()) {
        // .. Your code
    } else {
       echo $db->getError();
    } 
