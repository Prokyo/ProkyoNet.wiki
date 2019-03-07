- Create new instance of `ProkyoClient`
- Call `connect` method with the parameters 
  - host -> example: `"127.0.0.1"`
  - port -> example: `1337`
  - thread count -> example: `1`

```java
ProkyoClient client = new ProkyoClient();

try {
	System.out.println("[Client] Connecting..."); // logging the startup of the client
	client.connect("127.0.0.1", 1337, 1); // starts the client and connects to host 127.0.0.1 with port 1337 and 1 thread
} catch (InterruptedException exception) {
	exception.printStackTrace();
}
```