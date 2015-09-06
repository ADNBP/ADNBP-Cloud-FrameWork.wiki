# Securing your api access for you clients
Many times you want to provide a security layer in you API connection for a specific client. To do that you can ask for a specific HEADER: X-CLOUDFRAMEWORK-SECURITY

**The format of this header will be: {id}__{timezone}__{microtime}__{hash}**

