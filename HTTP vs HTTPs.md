What is HTTP ? 
this is a transfer protocol that the client sends as request message to the server. 
The http request message includes
Method: GET/ POST/ DELETE etc
and headers like
browser version
accepted language
connection etc...

The client has a socket interface. there this will be sent via a TCP connection. The server recieves the http request from its socket interface and reply by sending a http response
We know that TCP is a 3 way handshake. so the client first intiaites the connection.

This http is of two types 
Persistent connection
Non persistent connection

Non persistent connection is nothing but once the response is sent from the server it adds a header in the response as connection close. This will close the connection.
Again a new TCP will be initiated for the next request.

In persisitent connection a single connection is used over a series of request with a experiental time. Until then the connection will stay open.

**Multiplexing:** HTTP/1.1 requires browsers to open multiple TCP connections to download files simultaneously, which can lead to connection bottlenecks. HTTP/2 utilizes a single connection to send and receive multiple requests at once.

HTTPS & TLS:

```
Client → Server : "hello, here are cipher suites I support"
Server → Client : certificate (contains public key) + chosen cipher
Client          : verifies certificate against CA
Client → Server : session key encrypted with server's public key
Both            : derive symmetric session key, communication begins
```

