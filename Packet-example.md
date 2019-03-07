This is an example packet class for sending/receiving a message as `String`.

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
