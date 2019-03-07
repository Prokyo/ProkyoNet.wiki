# Create server

Instantiate the `ProkyoServer` class. This class handles the server and waits for clients to connect.

```java
ProkyoServer server = new ProkyoServer();
```

# Start server

- Use the `start` method to start the server (See [ProkyoServer](https://github.com/Prokyo/ProkyoNet/blob/develop/server/src/main/java/de/prokyo/network/server/ProkyoServer.java) class)

| Parameter | Type |  Description | Example | 
| --- | --- | --- | --- |
| host | `String` |Host the server should listen on | `127.0.0.1` | 
| port | `int` | Port the server | `1337` | 
| threads | `int` | Count of threads the server should use | `1` | 

```java
try {
	server.start("127.0.0.1", 1337, 1); // starts the server on host 127.0.0.1 with port 1337 and 1 thread
} catch (InterruptedException exception) {
	exception.printStackTrace();
}
```