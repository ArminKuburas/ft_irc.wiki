# External functions

| **Function**       | **Type**      | **Arguments**                                           | **Description**                                         | **Observations**                                      |
|-------------------|---------------|-------------------------------------------------------|-------------------------------------------------------|-----------------------------------------------------|
| **[accept](https://github.com/ArminKuburas/ft_irc/wiki/Functions#accept)**       | **System**    | `(int sockfd, struct sockaddr *addr, socklen_t *addrlen)` | Accepts an incoming client connection.                 | Blocking call until a client connects.               |
| **[bind](https://github.com/ArminKuburas/ft_irc/wiki/Functions#bind)**         | **System**    | `(int sockfd, const struct sockaddr *addr, socklen_t addrlen)` | Assigns an IP address and port to a socket.            | Used on server side to claim a port.                 |
| **`close`**        | **System**    | `(int fd)`                                              | Closes a file descriptor (socket, file, etc.).         | Releases resources, works with files or sockets.     |
| **[connect](https://github.com/ArminKuburas/ft_irc/wiki/Functions#connect)**      | **System**    | `(int sockfd, const struct sockaddr *addr, socklen_t addrlen)` | Connects a client socket to a server socket.           | Used on the client side to establish a connection.   |
| **[fcntl](https://github.com/ArminKuburas/ft_irc/wiki/Functions#fcntl)**        | **System**    | `(int fd, int cmd, ...)`                                | Modifies file descriptor properties.                   | Used for file locking, non-blocking I/O, etc.        |
| **`freeaddrinfo`** | **System**    | `(struct addrinfo *res)`                                | Frees memory allocated by `getaddrinfo`.               | Must be called to avoid memory leaks.                |
| **`fstat`**        | **System**    | `(int fd, struct stat *buf)`                            | Gets file metadata (size, permissions, etc.).          | Used to inspect files or sockets.                    |
| **`getaddrinfo`**  | **System**    | `(const char *node, const char *service, const struct addrinfo *hints, struct addrinfo **res)` | Resolves a domain name to an IP.                      | Supports both IPv4 and IPv6.                         |
| **`gethostbyname`**| **System**    | `(const char *name)`                                    | Resolves a domain name to an IP.                       | Deprecated, use `getaddrinfo` instead.               |
| **`getprotobyname`**| **System**   | `(const char *name)`                                    | Gets protocol number for "tcp", "udp", etc.            | Rarely used directly, as protocols are predefined.   |
| **[htons](https://github.com/ArminKuburas/ft_irc/wiki/Functions#htons)**        | **C**         | `(uint16_t hostshort)`                                  | Converts 16-bit value from host to network byte order. | Used to send port numbers over a network.            |
| **[htonl](https://github.com/ArminKuburas/ft_irc/wiki/Functions#htonl)**        | **C**         | `(uint32_t hostlong)`                                   | Converts 32-bit value from host to network byte order. | Used to send integers (like IPs) over a network.     |
| **`inet_addr`**    | **C**         | `(const char *cp)`                                      | Converts an IP address (string) to a 32-bit binary.    | Converts human-readable IP to binary.                |
| **`inet_ntoa`**    | **C**         | `(struct in_addr in)`                                   | Converts a 32-bit binary IP to dotted decimal format.  | Opposite of `inet_addr`.                             |
| **[listen](https://github.com/ArminKuburas/ft_irc/wiki/Functions#listen)**       | **System**    | `(int sockfd, int backlog)`                             | Prepares a socket to accept incoming connections.      | Used on server side, calls `accept` next.            |
| **`lseek`**        | **System**    | `(int fd, off_t offset, int whence)`                    | Moves the file cursor to a specific position.          | Used with `SEEK_SET`, `SEEK_CUR`, `SEEK_END`.         |
| **[ntohl](https://github.com/ArminKuburas/ft_irc/wiki/Functions#ntohl)**        | **C**         | `(uint32_t netlong)`                                    | Converts 32-bit value from network to host byte order. | Used to receive 32-bit integers from the network.    |
| **[ntohs](https://github.com/ArminKuburas/ft_irc/wiki/Functions#ntohs)**        | **C**         | `(uint16_t netshort)`                                   | Converts 16-bit value from network to host byte order. | Used to receive port numbers from the network.       |
| **[poll](https://github.com/ArminKuburas/ft_irc/wiki/Functions#poll)**         | **System**    | `(struct pollfd *fds, nfds_t nfds, int timeout)`        | Monitors multiple file descriptors for events.         | Waits for data on multiple fds (like `select`).      |
| **`recv`**         | **System**    | `(int sockfd, void *buf, size_t len, int flags)`        | Receives data from a connected socket.                 | Used to read data from a TCP/UDP connection.         |
| **`send`**         | **System**    | `(int sockfd, const void *buf, size_t len, int flags)`  | Sends data to a connected socket.                      | Used to send data in TCP/UDP connections.            |
| **`setsockopt`**   | **System**    | `(int sockfd, int level, int optname, const void *optval, socklen_t optlen)` | Sets options for a socket. | Examples: `SO_REUSEADDR`, `SO_RCVTIMEO`.           |
| **`signal`**       | **C**         | `(int signum, sighandler_t handler)`                   | Sets a signal handler for system signals.              | Used to catch `SIGINT` (Ctrl+C) for clean shutdown.  |
| **[socket](https://github.com/ArminKuburas/ft_irc/wiki/Functions#socket)**       | **System**    | `(int domain, int type, int protocol)`                 | Creates a socket for network communication.            | Used for **AF_INET**, **SOCK_STREAM**, **SOCK_DGRAM**.|
| **[getsockname](https://github.com/ArminKuburas/ft_irc/wiki/Functions#getsockname)**       | **System**    | `(int sockfd, struct sockaddr *addr, socklen_t *addrlen)`                 | Retrieves the local address information (IP).            | Provide information after a socket has been created.|


___

# accept

## Synopsis

The `accept()` function is used by a server application to accept an incoming connection request from a client.
- When a client tries to connect to a listening socket (set up with `listen()`), the connection request is queued.
- `accept()` extracts the first connection request from the queue and creates a new socket specifically for communicating with that client.

`#include <sys/socket.h`

## Function parameters and return values

```c
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

- `sockfd` The file descriptor of the listening socket (created with `socket()` and set to listening mode with `listening()`);
- `addr` A pointer to a `sockaddr` structure where the address of the connecting client will be stored (e.g., `sockaddr_in` for IPv4 or `sockaddr_in6` for IPv6). Pass `NULL` if you don't need the client's address;
- `addrlen` A pointer to a variable that specifies the size of the `sockaddr` structure. On return, this variable is updated with the actual size of the client address.
## Return values

- Upon **success** it returns a new file descriptor for the socket connected to the client. This socket is used for communication with the client.
- Upon **failure** it returns -1 and sets `errno` appropriately.

### **Common Errors (`errno`)**

1. **`EAGAIN` or `EWOULDBLOCK`**:
    - The socket is marked as non-blocking, and no pending connections are available.
2. **`EBADF`**:
    - The `sockfd` is not a valid file descriptor.
3. **`EINTR`**:
    - The `accept()` call was interrupted by a signal before a connection could be established.
4. **`EINVAL`**:
    - The socket is not listening for connections, or the arguments are invalid.
5. **`EMFILE` or `ENFILE`**:
    - The process or system has reached the maximum number of open file descriptors.

### How It Works

1. **Listening Socket**:
    - A socket must be created, bound to an address/port using `bind`, and marked as listening with `listen`.
2. **Queue Management**: 
    - Incoming connection requests are queued by the kernel (up to the limit specified in `listen`.
    - `accept()` retrieves the first pending connection request from this queue.
3. **New Socket Creation**:
    - A new socket is created for the specific client connection.
    - The listening socket (`sockfd`) remains open and can continue to accept additional connections.
4. **Client Address Retrieval**:
    - If `addr` is not `NULL`, the function fills the structure with the client’s address (IP and port) and updates `addrlen` with its size.

____
# bind

## Synopsis

bind a name to a socket.

`#include <sys/socket.h>`

## Function and paramaters 

```c
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

- `sockfd` socket file descriptor obtained with the method `socket`, binding the socket to the address and port;
- `addr (pointer to struct sockaddr)` 
- `addr` length of address structure;

____
# fcntl

## Synopsis

The `fcntl()` function is versatile system call in Unix-like operating systems, used to manipulate the properties of file descriptors. It is often used for operations such as setting a socket to non-blocking mode, duplicating file descriptors, or managing locks on files.

`#include <fcntl.h>`
## Function and parameters

```c
int fcntl(int fd, int cmd, ... /* arg */);
```

The `fcntl()` function performs various operations on a file descriptor. These operations are determined by the command `cmd` parameter, and some may require an additional argument.

- `fd` The file descriptor to operate on. This can be any file descriptor, including those for files, pipes, or sockets;
- `cmd` The operation to perform. Common commands include:
	- `F_GETFL` get the file descriptors current flags (e.g., blocking or non-blocking mode);
	- `F_SETFL` set the file descriptors flags;
	- `F_GETFD` get the file descriptors flags (close-on-exec);
	- `F_SETFD` set the file descriptor flags (close-on-exec);
- `arg` An optional argument required for some commands, depending on the operation. For example, setting flags with `F_SETFL` requires passing the desired flags as an argument.
## Return values

- Upon success it return a non-negative value, typically `0`, or the requested information (e.g., flags for `F_GETFL`);
- Upon failure it returns `-1` and sets `errno` to indicate the error.

### **Setting a Socket to Non-Blocking Mode**

To set a socket to non-blocking mode:

1. Use `fcntl()` with `F_GETFL` to retrieve the current file descriptor flags.
2. Use `fcntl()` with `F_SETFL` to add the `O_NONBLOCK` flag to the retrieved flags.

Here’s a step-by-step explanation of non-blocking mode:

- In **blocking mode** (default), calls like `accept()` or `recv()` will pause the program until data is available or a connection is established.
- In **non-blocking mode**, these calls return immediately if they cannot proceed, typically setting `errno` to `EAGAIN` or `EWOULDBLOCK`.

____
# htonl

## Synopsis

Host to network long

Converts a 32-bit integer (commonly an IPv4 address) from host byte order to network byte order (big-endian).

In sum: from **LITTLE-ENDIAN** to **BIG-ENDIAN**

`#include <arpa/inet.h>`

## Function and parameters

The function contains only one parameter:

- `uint32_t hostlong` 32-bit unsigned integer in host byte order, such as an IPv4 address.
## Return value

The function returns a 32-bit unsigned integer converted network byte order (big-endian)
____
# htons

## Synposis

`htons()` stands for **Host to Network Short**. Its primary purpose is to convert a 16-bit number (typically a port number) from the host's byte order (endiannesss) to **network byte order**, which is big-endian.
#### **Byte Order**
- Host byte order: different systerms represent multi-byte numbers differently:
	- little-endian: least significant byte is stored first (e.g., x86 systems);
	- big-endian: most significant byte is stored first (e.g., some older systems);
- Network byte order: to ensure consistency in communication, all networking protocols use big-endian format. This is also known as **network byte order**.

`htons()` ensures that numbers are correctly converted to big-endian format before being transmitted over the network.

`#include <arpa/inet.h>`
## Function and parameters

```c
uint16_t htons(uint16_t hostshort);
```

- `hostshort` a 16-bit unsigned integer (typically a `port` number) in host byte order. The value to be converted.

## Return value

- It returns the converted value in 16-bit big-endian (network byte order).

### Related functions

- `ntohs` converts a 16-bit number from network byte order to host byte order;
- `ntohl` converts a 32-bit number from network byte order to host byte order.

____
# listen

## Synopsis

The `listen` function transitions a socket from its initial state (created by `socket`) into a state where it can accept incoming connection requests. It effectively marks the socket as a listening socket for server applications.

listen for connections on a socket. Without the listen function, a `socket` cannot accept connections using the `accept` function.

`#include <sys/socket.h`
## Function and parameters

```c
int listen(int sockfd, int backlog);
```

- `sockfd` The file descriptor of the socket to be marked as a listening socket. This socket must already be bound to an address an port using the `bind` function.
- `backlog` The maximum number of pending connection requests the kernel should queue for the socket. If more connection requests arrive than the backlog allows, additional requests are either ignored or refused, depending on the system configuration. The actual limit might be capped by the system's maximum queue size (e.g., `proc/sys/net/core/somaxconn` on linux).
## Return values

- 0 upon success;
- -1 upon failure and `errno` is set to indicate the error.

### **Common Errors (`errno`)**

1. **`EADDRINUSE`**:
    
    - The address is already in use, and the socket cannot be reused.
    - Use `setsockopt()` with `SO_REUSEADDR` to allow address reuse.
2. **`EBADF`**:
    
    - The file descriptor `sockfd` is invalid or not an open socket.
3. **`ENOTSOCK`**:
    
    - `sockfd` does not refer to a socket.
4. **`EOPNOTSUPP`**:
    
    - The socket type does not support listening (e.g., `SOCK_DGRAM`).
5. **`EINVAL`**:
    
    - The socket is not properly bound or is already in a listening state.

### **How `listen()` Works**

1. **Setup Phase**:
    
    - After creating a socket with `socket` and binding it to an address with `bind`, the server calls `listen` to prepare the socket for incoming connections.
2. **Backlog Queue**:
    
    - The kernel maintains a queue of incoming connection requests.
    - The `backlog` parameter defines the maximum number of pending connections that can wait in this queue before being processed by `accept`.
3. **Accepting Connections**:
    
    - Once the socket is in the listening state, the server can call `accept()` to handle connection requests one by one.

_____
# ntohl

## Synopsis

The function converts a 32-bit integer (commonly an IPv4 address) from network byte order (big-endian) to host byte order.

`#include <arpa/inet.h>`
## Function, parameters, and return values

```c
uint32_t ntohl(uint32_t netlong);
```

- `uint32_t netlong` a 32-bit integer in network byte order;
- The function returns a 32-bit integer converted to host byte order.
_____
# ntohs

## Synopsis

Network to host short (16-bit)

`#include <arpa/inet.h>`

## Function, parameter, and return values

```c
uint16_t ntohs(uint16_t netshort);
```

- `uint16_t netshort` a 16-bit unsigned integer in network byte order;
- The function returns a 16-bit unsigned integer converted to host byte order.

## Usage

When you receive a port number from the network, it will be in network byte order. Use `ntohs()` to convert it back to host byte order for proper interpretation.
_____
# socket

## Synopsis

Creates an endpoint for communication by opening  a fd that refers to the endpoint.

`#include <sys/socket.h>`

## Function and parameters

```c
int socket( int domain, int type, int protocol);
```

- `domain` specifies communication domain (ipv4 `AF_INET` or `AF_INET6` ipv6 for us);
- `type` socket type. Specifies the communication semantics. Some of the common values:
  1. `SOCK_STREAM` connection-oriented communication (e.g. TCP);
  2. `SOCK_DGRAM` connectionless communication (e.g. UDP);
  3. `SOCK_RAW` provides raw network protocol access;
- `protocol` specifies specific protocol to be used with the socket. It can be set automatically with `0`, but for guaranteed effect we should define what is required by the subject: `IPPROTO_TCP` (TCP v4/6)

## Return value

Upon success, the function returns a file descriptor for the new socket that is returned.

Upon error, it returns -1 and `errno` is set to indicate the error.

### **How Your IRC Server Will Use Sockets**

Here’s a typical flow for an IRC server using sockets:

1. **Create a Socket**:  
    Use the `socket()` function to create a listening socket.
    
2. **Bind to a `port`**:  
    Use the `bind` function to assign the socket to a specific [[port]] (e.g., 6667, the default for IRC servers).
    
3. **Listen for Connections**:  
    Use the `listen` function to allow the socket to accept incoming client connections.
    
4. **Accept Connections**:  
    Use the `accept()` function to create a new socket for each client that connects to the server.
    
5. **Send and Receive Data**:  
    Use functions like `send()` and `recv()` to handle messages exchanged between the server and clients.
    
6. **Close the Connection**:  
    Use the `close()` function to release resources when a client disconnects or when shutting down the server.
___

# connect

## Synopsis

Establishes a connection to a server. The function initiates a connection from a client socket to a server's socket. It is used in the context of connection-oriented protocols like **TCP**, as well as for establishing an association with a remote address for connectionless protocols like **UDP**

- **What It Does**: Establishes a connection between a client and server.
- **When to Use**: For client-side sockets to initiate communication with a remote server.
- **Common Use**: Combined with `socket()`, `bind()` (optional for clients), and `send()`/`recv()` to implement client-side networking.

`#include <sys/socket.h>`
## Function and parameters

```c
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

- `sockfd` Socket file descriptor. This is the file descriptor of the socket, returned by the [[socket]] function. It represents the client socket that will attempt to connect;
- `sockaddr` Socket address. A pointer to a `sockaddr` structure that specifies the server's address (IP and port) to connect to. For IPv4, this is typically cast from `sockaddr_in` and for IPv6 its usually `sockaddr_in6`;
- `addrlen` Address length. The size of the address structure pointed to by `addr`, in bytes. For `sockaddr_in` this is usually `sizeof(struct sockaddr_in)`.

## Return value

- Upon success the function returns `0`;
- Upon failure the function returns `-1` and sets `errno` accordingly.

### **How It Works**

1. When you call `connect()`, the operating system tries to establish a connection to the server specified by the address and port in the `sockaddr` structure.
2. For **TCP**, it performs a handshake to establish the connection.
3. For **UDP**, it doesn’t actually create a connection but associates the socket with the remote address for future operations.
___
# getsockname

## Synopsis

This is a utility in socket programming that retrieves the local address information (IP and port) of a socket. This is particularly useful if you want to know which address or port socket is bound to, especially when using dynamic port (port 0).

The primary purpose of `getsockname()` is to:

1. Retrieve the local address (IP and port) that a socket is bound to;
2. Provide this information after the socket has been created and potentially bound.

If you bind a socket to port 0 (letting the system assign a dynamic port), `getsockname()` allows you to find out which port was assigned.

`#include <sys/socket.h>`
## Function and parameters

```c
int getsockname(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

- `sockfd` The file descriptor of the socket whose address information you want to retrieve;
- `addr` A pointer to a `sockaddr` structure where the local address information will be stored. This is typically cast from a more specific type like `sockaddr_in` (for IPv4) or `sockaddr_in6` (for IPv6);
- `addrlen` A pointer to a variable that specifies the size of the `addr` structure. On input, this specifies the size of the buffer pointed to by `addr`. On output, it will be set to the actual size of the returned address structure.

## Return value

- Upon success it returns `0`;
- Upon failure it returns `-1` and sets `errno` accordingly.

## Common use case

The most common use case is after binding a socket with a wildcard address or port, such as:

- binding to `INADDR_ANY` (all available network interfaces);
- binding to port 0 to let the OS assign a random available port.

You can use `getsockname()` to retrieve the actual IP and port that the socket is using.
___
# poll

## Synopsis

Monitors multiple file descriptors (like sockets) to see if they are ready for I/O operations. It is flexible and able to handle large numbers of file descriptors efficiently.

- **What It Does**: Monitors multiple file descriptors for events like readiness to read or write.
- **When to Use**: For multiplexing I/O in servers and other networked applications.
- **Why It’s Useful**: Flexible, efficient, and portable across UNIX-like systems.

`#include <poll.h>`
## Function and parameters

```c
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

- `fds` Array of `struct pollfd`. A pointer to an array of `pollfd` structures that specify the file descriptors to monitor and the events of interest;
- `nfds` Number of file descriptors in the `fds` array;
- `timeout` Timeout in milliseconds. Specifies how long `poll()` should wait for an event:
	1. `timeout > 0` wait up to the specified number of milliseconds;
	2. `timeout == 0` return immediately, performing a non-blocking check;
	3. `timeout < 0` wait indefinitely until an event occurs.
## Return value

- `> 0` the number of file descriptors that have events;
- `0` timeout expired with no events;
- `-1` an error occurred and `errno` is set accordingly.
## pollfd

```c
struct pollfd
{
	int fd;           // file descriptor to monitor
	short events;     // events to monitor (input)
	short revents;    // events that occurred (output)
};
```

- `fd` the file descriptor to monitor. Set this to the socket or file descriptor you are interested in;
- `events` input flags specifying what you are monitoring. Common values include:
	1. `POLLIN` ready for reading.
	2. `POLLOUT` ready for writing.
	3. `POLLERR` error condition.
	4. `POLLHUP` hang-up occurred.
	5. `POLLPRI` urgent data is available.
- `revents` output flags that indicate what actually happened on the file descriptor.

## How it works

1. You populate an array of [[pool#pollfd]] structures with the file descriptors and events of interest;
2. Call `poll()` with the array, the number of entries, and a timeout;
3. Inspect the `revents` field of each `pollfd` structure to determine which events occurred.
___
# setsockopt

## Synopsis

Used to configure options in the socket. Requires previously open socket.

(under work)