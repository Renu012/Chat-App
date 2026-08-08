# Chat-App

A simple multi-client chat application built in Java using socket programming. One `ChatServer` handles multiple connected `ChatClient` instances, relaying messages between all connected users in real time.

## Features

- Multi-client support over TCP sockets
- Real-time message broadcasting from the server to all connected clients
- Simple console-based client interface
- Lightweight — no external dependencies, pure Java

## Project Structure

```
Chat-App/
└── ChatApp/
    ├── ChatServer.java   # Server: accepts client connections and broadcasts messages
    └── ChatClient.java   # Client: connects to the server, sends and receives messages
```

## Requirements

- Java Development Kit (JDK) 8 or later

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Renu012/Chat-App.git
cd Chat-App/ChatApp
```

### 2. Compile the source files

```bash
javac ChatServer.java ChatClient.java
```

### 3. Start the server

```bash
java ChatServer
```

The server will start listening for incoming client connections.

### 4. Start one or more clients

In separate terminal windows:

```bash
java ChatClient
```

Each client connects to the running server. Messages typed in one client are broadcast to all other connected clients.

## How It Works

- **ChatServer.java** — Listens on a socket, accepts incoming client connections, and spawns a handler (typically thread-based) for each client. Incoming messages from any client are broadcast to all other connected clients.
- **ChatClient.java** — Connects to the server's host and port, then runs two concurrent tasks: reading user input from the console and sending it to the server, and listening for incoming messages from the server to display.

## Notes

- Make sure the server is running **before** starting any clients.
- If running client and server on different machines, update the host/IP address in `ChatClient.java` to point to the server's address instead of `localhost`.
- Default port and host values are defined in the source files — adjust them there if needed.

## License

No license specified. Feel free to fork and adapt for your own use, or add a license of your choice.
