# Send packet from client to server
```java
ProkyoClient client = // create and connect client (see wiki)

client.sendPacket(new MessagePacket("This is an example message wohoo"));
```

# Send packet from server to client
- You can get a ClientConnection from events that are fired. Like in [ConnectionTest.java#L86](https://github.com/Prokyo/ProkyoNet/blob/0d0752825dbfcdc91570c1078438a79d9d912139/unit-test/src/test/java/de/prokyo/network/ConnectionTest.java#L86) for example

```java
ClientConnection clientConnection = // a connection from a client

clientConnection.sendPacket(new MessagePacket("This is an example message wohoo"));
```
