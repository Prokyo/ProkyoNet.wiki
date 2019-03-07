# Create server

Instantiate the `ProkyoServer` class. This class handles the server and waits for clients to connect.

```java
ProkyoServer server = new ProkyoServer();
```

# Start server

- Use the `start` method to start the server (See [ProkyoServer](https://github.com/Prokyo/ProkyoNet/blob/develop/server/src/main/java/de/prokyo/network/server/ProkyoServer.java) class)

| Parameter | Type |  Description | Example | 
| --- | --- | --- | --- |
| host | `String` | `127.0.0.1` | Host the server should listen on |
| port | `int` | `1337` | Port the server |
| threads | `int` | `1` | How many threads should the server use? |

```java
try {
	server.start("127.0.0.1", 1337, 1); // starts the server on host 127.0.0.1 with port 1337 and 1 thread
} catch (InterruptedException exception) {
	exception.printStackTrace();
}
```