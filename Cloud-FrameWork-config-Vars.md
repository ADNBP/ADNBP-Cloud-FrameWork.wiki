You can see many default config vars in [ADNBP/config.php](https://github.com/ADNBP/ADNBP-Cloud-FrameWork/blob/master/ADNBP/config.php). You can rewrite the values in your own 'CloudApp' under the directory {webapp}/config/config.php

# config/config.php 

## System vars (array)$this->system
* `$this->system['stream_context_default']`: it defines the default context for getCloudServiceResponse call (it uses file_get_content). It has been optimised for GAE. 

## Config var (method)$this->setConf({var},{value});

The behaviour of the framwork can be configured with a specific set of config vars. The syntax is: 
`$this->setConf({key},(multi-type){content});`. Lets explore the main config vars:

### Cache
* $this->setConf("activeCache",[true,default=false]); // Active the cache by default.

> With this property activated you can use: 
* `$this->setCache({key},(muti-type){data}) `
* `$this->getCache({key})`. 
* `$this->deleteCache({key})`.

Also you can active manually using `$this->initCache([namespace]);`

### Content management and Dictionaries
CloudFrameWork can use multilingual content-managment info using: `$this->t({Cat},{Key});`. The info has to be stored in files with the format: {Cat}_{lang}.json. By default the system is going to look into 
**{path_to_webapp}/localize** directory.

To change the path where to locate the files you can set:
* $this->setConf("LocalizePath",{path}); // {path} can be a bucket: 'gs://{bucket}/{dir}[/..]'

> With this property activated you can use: 
* `echo $this->t('{cat1}',{key1}); // it does a htmlentities of the content`
* `echo $this->t('{cat1}',{key1},true); // it shows the content in raw format`

It will try to find a content json in $this->getConf("LocalizePath") ./{lang}_{cat1}.json

### External content management from cloud.adnbp.com
You can use the services from Cloud Services indicating that the contents will come from a external service avoiding to change manually and deploy your solution each time. It requires that you configure 'LocalizePath' as a bucket.
The external service requires also an CloudServiceKey provided by ADNBP.
To activate this:
    
    $this->setConf('CloudServiceDictionary',true);
    $this->setConf('CloudServiceKey','KEY_PROVIDED_BY_CLOUD_SERVICES');
    $this->setConf("LocalizePath",'gs://{bucket}/{path}');`