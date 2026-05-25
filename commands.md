# Basic Socket.io Commands

## Server-Side (`index.js`)

- **`io.on("connection", (socket) => { ... })`**
  Listens for a new client connecting to your server. All of your other socket code usually goes inside this callback.
- **`socket.on("event-name", (data) => { ... })`**
  Listens for a specific custom event (like `"user-message"`) coming from that specific client.
- **`socket.emit("event-name", data)`**
  Sends a message back to **only** the specific client that triggered the event.
- **`io.emit("event-name", data)`**
  Sends a message to **everyone** connected to the server.
- **`socket.broadcast.emit("event-name", data)`**
  Sends a message to **everyone else except** the client who triggered the event (useful for "User X has joined the chat" messages).
- **`socket.join("room-name")`**
  Puts the socket into a specific "room" (useful for private chats or grouping users).

## Client-Side (`index.html`)

- **`const socket = io();`**
  Connects the client's browser to your Socket.io server.
- **`socket.emit("event-name", data)`**
  Sends a message/event from the client browser to the server.
- **`socket.on("event-name", (data) => { ... })`**
  Listens for messages/events sent from the server to the client.

## Summary of the Flow

1. Someone uses `.emit("my-event", "Hello!")` to send a message.
2. The other side uses `.on("my-event", (msg) => { ... })` to receive and read that message.
