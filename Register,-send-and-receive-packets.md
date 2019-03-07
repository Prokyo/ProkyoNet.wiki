# Register packets
You have to register the packets you want to send or receive in the packet registry.

Parameters of the `register` method:
- Packet class (`Class<Packet>`) -> example: `MessagePacket.class`
- Packet ID -> example: `0x01`

```java
PacketRegistry.INSTANCE.register(MessagePacket.class, 0x01);
```

# Example packet class

Here an example packet class for sending/receiving a message as `String`:

```java
import de.prokyo.network.common.buffer.PacketBuffer;
import de.prokyo.network.common.packet.Packet;

public class MessagePacket implements Packet {

    private String message;

    public MessagePacket(String message) {
        this.message = message;
    }

    public void encode(PacketBuffer packetBuffer) {
        packetBuffer.writeString(this.message); // write message string to PacketBuffer
    }

    public void decode(PacketBuffer packetBuffer) {
        this.message = packetBuffer.readString(); // read message string from PacketBuffer
    }

}
```

# How to send a packet

I will use the `MessagePacket` from above for this example.

## Send packet from client to server
```java
ProkyoClient client = // create and connect client (see wiki)

client.sendPacket(new MessagePacket("This is an example message wohoo"));
```

## Send packet from server to client
- You can get a ClientConnection from events that are fired. Like in [ConnectionTest.java#L86](https://github.com/Prokyo/ProkyoNet/blob/0d0752825dbfcdc91570c1078438a79d9d912139/unit-test/src/test/java/de/prokyo/network/ConnectionTest.java#L86) for example

```java
ClientConnection clientConnection = // a connection from a client

clientConnection.sendPacket(new MessagePacket("This is an example message wohoo"));
```

# How to receive a packet



