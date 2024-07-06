# Objects
As said in the introduction page, Objects are the only data type in Satori and these are polymorphic, these can be a graph node, a JSON object, a string entry or all at once. Satori allows interactions among objects without caring about their kind. All functions are avaible to all Objects. All objects have the following fields and they must be specified when an object is created **(only if you're working with the sockets method and not with the integrations for js or go)**

- key -> **(Optional)** A string key for accessing the object, if not provided an uuid_v4 will be generated
- data -> Custom fields specified by the developer
- vertices -> A string array containing the neighbors of the object in a graph, these can be other objects of the same or other types or even strings that don't point to any key in the database
- type -> A string describing the type of the object
- expires -> Bool set to true if the object has an expiration time
- expiration_time -> Expiration time in miliseconds, -1 if no expiration time

# Operations
Operations or commands are the querys you make to the database, these are simple commands such as SET, GET, PUT, DELETE. There are more than 30 operations in Satori ranging from data to system operations. Data operations modify the objects in the database and system operations modify the behavior of the system

## Users
When authentication is enabled, users are the only ones who can access the database, they can have roles that limit their capacity to access and modify the data, all users must have:

- Username -> Self explanatory
- Token -> User Auth token given by Satori at the creation of the user (except when creating the root user)
- Role -> admin || user || reader

## References
References are strings that point to an specific object, an example of this is an email that points to an user

```js
test@gmail.com -> Object(test_username)
```

## Network Password

Is encouraged to set a network password in order to ensure a secure communication among all nodes without security flaws. All nodes in the same network must have the same network password


## Nodes
If you are using Satori distributed capabilities each Satori instance is called a node. Nodes can have one of the following types: *normal and load balancer*.
