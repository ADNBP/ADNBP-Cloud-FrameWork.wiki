# Cloud Service Reporting
This class has been created to facilitate data explorer and make easy the report creation.

## Coding:
It only requires a logic file with the following structure:
```
// Class loading and object creation
$this -> loadClass('reporting/CloudServiceReporting');
$report = new CloudServiceReporting();

// Uses the methods to report
 ....
 ....

// This logic uses reporting output.
$this -> setConf("templateVarContent", "output");
$output = $report -> output();
if($report->error) $this->addError($report->errorMsg);
```

## Type of reports:
This class has implemented the method: `$report -> add(string $type[,mixed $param1 [,mixed $params2[,..]]]);`
The following $types of reports and widgets are supported:
* header
* row
* col
* container
* simpletable
* table
* buttoninfo
* barcode
* tree
* dygraph

## header
![Header](http://drive.google.com/uc?export=view&id=0B5Hz2q4YesjSTUdVT2dXNjNNYWs)