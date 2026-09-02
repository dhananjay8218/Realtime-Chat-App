# realtime-chat-app

React client for a real-time chat over Socket.IO. Join a room by name, send messages, and see who is in the room. The Node.js and Socket.IO server runs separately; point the client at it in `src/components/Chat/Chat.js`.

## Components

- `Join`: name and room form
- `Chat`: socket connection, message state, layout
- `InfoBar`, `Input`, `Messages`, `Message`: chat header, composer, message list and bubble
- `TextContainer`: list of users currently in the room

## Stack

React 16, socket.io-client 2, Create React App.

## Run

```sh
npm install
npm start   # http://localhost:3000
```
