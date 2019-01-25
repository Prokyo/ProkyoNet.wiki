# Creating and starting the server

```PacketRegistry.getInstance().register(OurPacket.class, 0x01); // register your packets, but never use negative numbers

ProkyoServer server = new ProkyoServer(); // create new instance

try {
	System.out.println("[Server] starting..."); // logging the startup of the server
	server.start("127.0.0.1", 1337, 1); // starts the server on host 127.0.0.1 with port 1337 and 1 thread actually
} catch (InterruptedException ex) {
	ex.printStackTrace();
}
```

# Creating and connecting the client

```
PacketRegistry.getInstance().register(OurPacket.class, 0x01); // register your packets, but never use negative numbers

ProkyoClient client = new ProkyoClient();

try {
	System.out.println("[Client] Connecting..."); // logging the startup of the client
	client.connect("127.0.0.1", 1337, 1); // starts the client and connects to the host 127.0.0.1 with port 1337 and 1 thread actually
} catch (InterruptedException e) {
	e.printStackTrace();
}
```

# Sending packet
Client:
```
client.sendPacket(new YourPacket());
```

Server:
```
server.sendPacket(new YourPacket());
```