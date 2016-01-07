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