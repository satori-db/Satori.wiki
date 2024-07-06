
Satori's purpouse is to guve the developer abosulte control and power over their app data without having to learn complicate subjects or commands. Satori provides interfaces to make all the querys to your database as easy as calling a function. The data you will store in Satori will be stored in an special instance called an object. Objects in Satori are the basic and only data type that exists, an object can be a JSON Document, a string entry, a graph node or all of them at the same time. Satori functions are avaible to all objects, their type doesn't matter. Objects can interact and refer to each other no matter if they are of a different kind, for instance: a graph node can have a JSON Document as neighbor, or a string entry.

# Fast
Satori querys are fast even in the free plan but with the Hyper-Cache technology all querys can be execute in logN time being N the size of the collection (this complexity can increment if you are in a distirbuted enviroment to num_nodes*logN complexity)

# Secure
Satori objects can be encrpyted. All satori functions excpet DFS work with encrypted objects without needing to decrypt them. Also, the connection between a client and a Satori instance or among Satori instances is secure, out of the box.

# Memory savings
Due to Satori's nature, it can be really memory consuming, to tackle this issue Satori has a built in memory saving system that activates when the 80% of the memory of the machine is depleted

# Distributed (beta)
Satori allows you to scale horizontally deploying more Satori instances. This feature is still in experimental mode and it's recommended to use it carefully, any bugs relating this feature or any other can be reported in the Issues section or email directly to [satori@satoridb.com](mailto:satori@satoridb.com)

# Comming soon
Satori fire plan (火) is comming with some exciting new features as Vector Storage, Time Series support, AI integrations and extensions, stay tunned via email or Satori's social media accounts



