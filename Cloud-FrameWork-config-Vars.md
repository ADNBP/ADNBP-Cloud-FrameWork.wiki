# config/config.php 
The behaviour of the system can be configured with a specific set of config vars. The syntax is: 
`$this->setConf({key},(multi-type){content});`. Lets explore the main config vars:

## Cache
* $this->setConf("activeCache",[true,default=false]); // Active the cache by default.

> With this property activated you can use: `$this->setCache({key},(muti-type){data}) and $this->getCache({key})`. Also you can active manually using `$this->initCache([namespace]);`

## Content management and Dictionaries
CloudFrameWork can use multilingual content-managment info using: `$this->t({Cat},{Key});`. The info has to be stored in files with the format: {Cat}_{lang}.json. By default the system is going to look into 
**{path_to_webapp}/localize** directory.

To activate this properties you can use:
* $this->setConf("LocalizePath",{path}); // {path} can be a bucket: 'gs://{bucket}/{dir}[/..]'