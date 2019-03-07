You have to register the packets you want to send or receive in the packet registry.

Use the `register` method from the [PacketRegistry](https://github.com/Prokyo/ProkyoNet/blob/develop/common/src/main/java/de/prokyo/network/common/packet/PacketRegistry.java) class.

| Parameter | Type |  Description | Example | 
| --- | --- | --- | --- |
| clazz | `Class<? extends Packet> ` | The class of the packet you want to register | `MessagePacket.class` | 
| packetId | `int` | ID of the packet (**should not be negative**) | `1337` | 

Example for the [MessagePacket](https://github.com/Prokyo/ProkyoNet/wiki/Example-packet-class) class:
```java
PacketRegistry.INSTANCE.register(MessagePacket.class, 0x01);
```
