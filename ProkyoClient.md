# Create client

Instantiate the `ProkyoClient` class. This class handles the client connection.

```java
ProkyoClient client = new ProkyoClient();
```

# Connect to server

- Use the `connect` method to connect to server (See [ProkyoClient](https://github.com/Prokyo/ProkyoNet/blob/develop/client/src/main/java/de/prokyo/network/client/ProkyoClient.java) class)

| Parameter | Type |  Description | Example | 
| --- | --- | --- | --- |
| host | `String` | Host the client should connect to | `127.0.0.1` | 
| port | `int` | Port of the host the client should target | `1337` | 
| threads | `int` | How many threads should the client use? | `1` | 

```java
try {
	client.connect("127.0.0.1", 1337, 1); // client connects to host 127.0.0.1 with port 1337 and 1 thread
} catch (InterruptedException exception) {
	exception.printStackTrace();
}
```