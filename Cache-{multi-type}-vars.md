# CloudFrameWork allows cache Objects and Data
To increase the performance you can cache Objects and Data
## start

    $this -> initCache();

## setCache
    $dataObject = ... whatever;
    $this -> setCache("{unique-id}",$dataObject);

## getCache
    $dataObject = $this -> getCache("{unique-id}");