# Implement your own REST API
## `<yourdomain>/CloudFrameWorkService/<yourservice>` is the way to extend the REST API in your portal with CF.

# AuthAPIControl
The implementation of authorization for CF(REST API) is based on receiving a specifc headers:
* X-Cloudservice-Id: ID created in your API implmentation
* X-Cloudservice-Date: time() of the call
* X-Cloudservice-Signature: The signature of the previous data with a pregenerated TOKEN.

### Example:
`<?php`
`$msgerror='';`
`// checkAPIAuth`
`if($this->checkAPIAuth($msgerror)) {`
`//... your code`
`} else {`
`die($msgerror);`
`}`
`?>`