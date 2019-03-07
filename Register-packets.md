# Register packets
You have to register the packets you want to send or receive in the packet registry.

Parameters of the `register` method:
- Packet class (`Class<Packet>`) -> example: `MessagePacket.class`
- Packet ID -> example: `0x01`

```java
PacketRegistry.INSTANCE.register(MessagePacket.class, 0x01);
```
