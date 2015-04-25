# config/config.php 
The behaviour of the system can be configured with a specific set of config vars. The syntax is: 
`$this->setConf({key},(multi-type){content});`. Lets explore the main config vars:

## Cache
* $this->setConf("activeCache",[true,default=false]); // Active the cache by default.

> With this property actived you can use: `$this->setCache({key},(muti-type){data}) and $this->getCache({key})`
