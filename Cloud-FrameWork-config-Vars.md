# config/config.php 
The behaviour of the system can be configured with a specific set of config vars. The syntax is: 
`$this->setConf({key},(multi-type){content});`. Lets explore the main config vars:

## System
* $this->setConf("activeCache",[true,default=false]); // Active the cache by default.
