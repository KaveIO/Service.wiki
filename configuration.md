# Configuration 
Part of the configuration of the Service happens through the database and part through the configuration files. This section deals with the hard configuration through the files. For more insight on the configuration through the database we would revere to the [authorization](authorization) section.

## application.properties
The basic configuration is pretty straight forward. We currently supply the following parameters: 

```properties
   ds.server.name=DataService
   ds.server.host=localhost
   ds.server.port=9000
```

Host should be set to the reachable name or address of the service. 

## mongo.properties
The service assumes a setup with multiple mongo databases. There is however one database to rule them all. This database is called the security database. Through the mongo.properties file it is possible to setup a connection to this database. 

```properties
   mongodb.username=sec
   mongodb.password=sec
   mongodb.port=27017
   mongodb.host=localhost
   mongodb.database=sec
```

## log4j.properties
... 


