# Introduction 
The proxy service is created In order to unify the API's within the Kave. Having a single API responsible for authentication and authorization makes the different services behind it easier to maintain. This service will take specific Rest calls and pass it on to a service lying behind it.

 - GET v1/proxy/{applicationId}/{name}
 - POST v1/proxy/{applicationId}/{name}

Both end points are conceptually identical. The http method is passed directly to the proxied service. 

## Configuration
Currently there is no rest endpoint to configure a proxy. Configuration should take place directly through a MongoDB collection called 'proxy' in the application database. Here documents like such can be placed: 

### Example
```json
{ 
  "name": "test", 
  "target": "https://localhost:8443/Service/v1/data/test/visitLayer", 
  "methods_allowed": ["GET", "POST"], 
  "username": "test", 
  "password": "admin"
  "disable_ssl": true
}
```

 - name: (required) The unique name by which the proxy is called
 - target: (required) The rest endpoint to which the incoming call is forwarded
 - methods_allowed: (required) the HTTP methods which will allowed for this proxy. Currently only GET and POST are supported
 - username: used for basic auth if applicable
 - password: used for basic auth if applicable
 - disable_ssl: set to true to allow for unsigned certificates on the proxied service

## Authorization
In order to be authorized for a proxy the current user needs to have a role with a matching allow role.

```json
{ 
  "name": "proxy_user", 
  "allow": [ 
    { "service": "proxy", "resource": "*", "rights": "cr" } 
  ] 
}
```



