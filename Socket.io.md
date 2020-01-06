> Featuring the fastest and most reliable real-time engine.

```js
import Factory from 'de-express';

Factory.createSocketServer({
  transports: ['websocket'],
  ..., // Socket.io options. Please see: https://socket.io/docs/server-api/#new-Server-httpServer-options
}, (io) => {
  io.on('connection', (socket) => {
    console.log(`new connection: ${socket.id}`);
  });
})
  .create(<your_module>, true|false) // Enable log.
  .then(({
    app,
    server, // http server.
  }) => {
    server.listen(8080);
  })
  .catch((error) => {
    throw error;
  });
```