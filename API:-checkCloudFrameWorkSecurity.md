# Securing your API access for your clients
Many times you want to provide a security layer in you API connection for a specific client. To do that you can ask for a specific HEADER: **X-CLOUDFRAMEWORK-SECURITY** with a security token generated.

The format of this header will be: `{id}__{timezone}__{microtime}__{hash}` where the `hash` is based in a **secret-key** shared with the client and an algorithm to compose the hash.

In Cloud Framework to configure this security follow the next steps:

## 1. Add `$this->setConf('CLOUDFRAMEWORK-ID-{id}'...`
Normally under config/config.php you can add as many as configurations you need with the format:

>
      $this->setConf('CLOUDFRAMEWORK-ID-{id}',
            array(
            'secret'=>'{secret-key}'
            ,'org_id'=>{org_id}
            [,{more info if you need}]
            ));

So, if you receive a header `X-CLOUDFRAMEWORK-SECURITY=myid__UTC_...` there must be a `$this->setConf('CLOUDFRAMEWORK-ID-myid'..` present.

## 2. Use checkCloudFrameWorkSecurity method
With the following simple code you can control the access to your API:

>
    if($api->checkCloudFrameWorkSecurity(600)) {
        $info = $api->getCloudFrameWorkSecurityInfo(); // if checkCloudFrameWorkSecurity has been passed we can get the array stored in getConf('CLOUDFRAMEWORK-ID-'.$id);
    }
    
    if(!$api->error) {
    .....
    }

This method will check if we are receiving a right token. If yes, you will get in `$info`the array defined in the configuration and if not, `$api->error` will value `true`.