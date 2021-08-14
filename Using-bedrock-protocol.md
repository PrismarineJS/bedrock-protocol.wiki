bedrock-protocol is a protocol library that allows nodejs programs to easily communicate with Minecraft servers and clients. The library provides a layer of abstraction ontop of the existing network protocol used for communication in Minecraft (Raknet/UDP). 

The library allows you to easily send and receive packets in JSON, authenticate clients and even handles some of the minimal boilerplate to get a client or server fully connected. Everything after the initial login, such as sending chunks or resource packs however is the responsibility of downstream programs to implement. There is no documentation for implementing any of this behavior beyond the protocol packet documentation. You can refer to the YML files here and here for information about packets with some notes on their usage. 

Providing a high level interface to Minecraft, such as handling movements or inventories is something that will in the future be handled by mineflayer, which already provides such an interface for Minecraft Java Edition. 

How do I do x with the protocol library ?
We do not have all the answers you’re looking for. If we did, this behavior would probably already be implemented in a higher library. All of the libraries from the protocol lib to mineflayer are open source. You can (and are absolutely encouraged to!) help contribute to implement many of these high level features for others to use. 

So how do you do anything?

There are many third party programs that work with Minecraft bedrock, such as PocketMine, DragonFly, GeyserMC, Nukkit, etc. which implement many of the functionality already and have done the bulk of the work for you. You can see what packets they send and the logic they implement and replicate it on-top of bedrock-protocol. If you know how to implement a specific feature, but need help with the bedrock-protocol side, you can on the Discord. 