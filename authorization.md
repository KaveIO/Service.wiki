# Authorization
The service uses a role based authorization schema. Before deployment the connection to the security database should be configured in a mongo.properties file. The security database contains two relevant collections: 

  - applications
  - users

Next to that every application database contains one:

  - roles 

collection. Here the actual rights per role are defined. 

## Collection: applications 
in this collection all applications are stored. Each LAS deployment is considered a separate application. The Service will retrieve the application database credentials here. 

### Example record: 
```json 
{ 
  "name" : "cb009Overwatch", 
  "database" : { 
    "username" : "las", 
    "host" : "mdb-001", 
    "password" : "XXXX", 
    "port" : 27017, 
    "database" : "cb009Overwatch" 
  } 
}
```
 - __name__:              the identifier for applications 
 - __database.username__: database connection information. Required!
 - __database.host__:     database connection information. Required!
 - __database.password__: database connection information. Required!
 - __database.port__:     database connection information. Required!
 - __database.database__: database connection information. Required!

## Collection: users
Each application can have multiple users. In this collection these are registered together with their roles. 

### Example record
```json 
{ 
  "username" : "cb018Overwatch", 
  "password" : "XXXX", 
  "roles" : [ 
    "cb018Overwatch.user"
  ]
}
```
 - __username__:           
 - __password__: 
 - __roles__: The roles applicable to this user. The roles here can written here in two ways: {applicationId}.{role} and {role}. The difference is that the first has given role only available in given application while the second has that role available in all applications.

## Collection: roles
Each application database should contain a roles collection describing the rights associated with roles. 

### Example record(s)
```json 
{ 
  "name": "user", 
  "deny": [ 
    { 
      "service": "data", 
      "resource": "trilaterationFitterLayer", 
      "rights": "*" 
    } 
  ], 
  "allow": [ 
    { 
      "service": "data", 
      "resource": "*", 
      "rights": "crd" 
    } 
  ] 
}
{ 
  "name": "admin", 
  "deny": [ ], 
  "allow": [ 
    { 
      "service": "data", 
      "resource": "*", 
      "rights": "*" 
    }, { 
      "service": "proxy", 
      "resource": "*", 
      "rights": "*" 
    } 
  ] 
}
```
 - __deny.X__:             A list of deny rules. Deny rules overrule allow rules
 - __deny.X.service__:     Name of the service to deny something for. 
 - __deny.X.resource__:    Name of the resource to deny something for. Wildcard * allowed
 - __deny.X.rights__:      Name of the right to deny. Wildcard * allowed. Possibilities: c, r, u, d (any order and combination)
 - __allow.Y__:            A list of allow rules. Deny rules overrule allow rules
 - __allow.Y.service__:    Name of the service to allow something for. 
 - __allow.Y.resource__:   Name of the resource to allow something for. Wildcard * allowed
 - __allow.Y.rights__:     Name of the right to allow. Wildcard * allowed. Possibilities: c, r, u, d (any order and combination)

Please note! The rights currently follow CRUD (Create, Read, Update, Delete) semantics and apply these on the aligned HTTP methods: 

 - Create: POST
 - Read: GET
 - Update: PUT
 - Delete: DELETE