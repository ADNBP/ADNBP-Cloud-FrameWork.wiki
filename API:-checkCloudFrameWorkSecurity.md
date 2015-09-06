# Securing your API access for your clients
Many times you want to provide a security layer in you API connection for a specific client. To do that you can ask for a specific HEADER: X-CLOUDFRAMEWORK-SECURITY

The format of this header will be: `{id}__{timezone}__{microtime}__{hash}` where the `hash` is based in a **secret-key** shared with the client and an algorithm to compose the hash.

In Cloud Framework to configure this security follow the next steps:

## 1. Add `$this->setConf('CLOUDFRAMEWORK-ID-bloombees',array('secret'=>{secret-key}[,..more info]));`
