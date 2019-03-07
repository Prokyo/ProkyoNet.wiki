- Create new instance of `ProkyoServer`
- Call `start` method with the parameters 
  - host -> example: `"127.0.0.1"`
  - port -> example: `1337`
  - thread count -> example: `1`

```java
ProkyoServer server = new ProkyoServer(); // create new instance

try {
	System.out.println("[Server] Starting..."); // logging the startup of the server
	server.start("127.0.0.1", 1337, 1); // starts the server on host 127.0.0.1 with port 1337 and 1 thread
} catch (InterruptedException exception) {
	exception.printStackTrace();
}
```