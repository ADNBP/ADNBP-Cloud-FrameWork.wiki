# Securing your API access for your clients
Many times you want to provide a security layer in you API connection for a specific client. To do that you can ask for a specific HEADER: X-CLOUDFRAMEWORK-SECURITY

The format of this header will be: `{id}__{timezone}__{microtime}__{hash}` where the `hash` is based in a **secret-key** shared with the client and an algorithm to compose the hash.

In Cloud Framework to configure this security follow the next steps:

## 1. Add `$this->setConf('CLOUDFRAMEWORK-ID-{id}'...`
Normally under config/config.php you can add as many as configurations you need with the format:

>'
      $this->setConf('CLOUDFRAMEWORK-ID-{id}',
            array(
            'secret'=>'{secret-key}'
            ,'org_id'=>{org_id}
            [,{more info if you need}]
            ));`