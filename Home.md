# Welcome to the ccerve wiki!

## 1. Dealing with the _Elephant_ I have been avoiding
Buckle your seatbelts because there will be heavy manual reading soon.
### 1.1 HTTP
I was a bit hand wavey before when it came to HTTP and stuff. This time I need
to define what version I am implementing, and actually read the proper reference
materials to implement it. Resources for this task:
- [Wikipedia](https://en.wikipedia.org/wiki/HTTP)  
- [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [HTTP Resources and Specifications](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/)
- [RFC 9110](https://datatracker.ietf.org/doc/html/rfc9110) for HTTP Semantics  
- [RFC 9112](https://datatracker.ietf.org/doc/html/rfc9112) for HTTP/1.
- [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986) for Uniform Resource Identifier (URI)  

### 1.2 Multiple connections at the same time
 Efficiently handle multiple connections at the same time. I came across two approaches:
- Non-Blocking I/O. I found [libevent](libevent.org) to be an interesting resource for this.
- [Thread Pool Pattern](https://en.wikipedia.org/wiki/Thread_pool).
I'll try to implement both approaches and see what works. This approach will provide a ideal
learning experience. 
 
#### Extra Resources:
- [Why should I use non-blocking or blocking sockets?](https://stackoverflow.com/questions/10654286/why-should-i-use-non-blocking-or-blocking-sockets)  
- [Thread Pool and Job Queue Architecture?](https://stackoverflow.com/questions/9611391/thread-pool-and-job-queue-architecture)

## 2. Socket Programming and TCP/IP
There are alot of gaps in my knowledge that need to be filled regarding socket programming. This is essential making a server
using sockets will require it.
For now, I'll only focus on linux while ignoring windows. I am delaying cross-platformness until later (maybe never).
- [RFC 9293](https://datatracker.ietf.org/doc/html/rfc9293)
- [When is SO_LINGER(0) required?](https://stackoverflow.com/questions/3757289/when-is-tcp-option-so-linger-0-required)
- [When/why to use s.shutdown(socket.SHUT_WR)?](https://stackoverflow.com/questions/35113723/when-why-to-use-s-shutdownsocket-shut-wr)
- [recv() returns 0](https://stackoverflow.com/questions/10526382/recv-returns-0)
- [FIN vs RST in TCP connections](https://stackoverflow.com/questions/13049828/fin-vs-rst-in-tcp-connections)
- [TIME_WAIT and its design implications for protocols and scalable client server systems](https://serverframework.com/asynchronousevents/2011/01/time-wait-and-its-design-implications-for-protocols-and-scalable-servers.html)
- [Socket Programming](https://www.ibm.com/docs/en/i/7.4.0?topic=communications-socket-programming)
- [TCP Connection Termination](https://www.geeksforgeeks.org/computer-networks/tcp-connection-termination/)

## 3. Server References
- [http-server implementation by trungams](https://github.com/trungams/http-server) and its [github.io page](https://trungams.github.io/2020-08-23-a-simple-http-server-from-scratch/)
- [CodeCrafters](https://app.codecrafters.io/courses/http-server/introduction)

## 3. Debugging Problems
- [Wireshark](https://www.wireshark.org/)
- [Linux Networking commands and scripts](https://linuxblog.io/linux-networking-commands-scripts/)
- [nethogs](https://github.com/raboof/nethogs)
## 4. Unrelated But Useful
- [dig - DNS Lookup Utility](https://www.geeksforgeeks.org/linux-unix/dig-command-in-linux-with-examples/)