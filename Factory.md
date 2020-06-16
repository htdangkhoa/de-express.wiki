## APIs

### async create(module, options)

> Map everything is defined at Module and Controller to Express application.

| Property | Type                  | Default |
| -------- | --------------------- | ------- |
| module   | `Module`              | None    |
| options  | `Boolean` or `Object` | None    |

```js
Factory.create(AppModule, true | false) // Enable log.
  .then(({ app }) => {
    app.listen(8080);
  })
  .catch((error) => {
    throw error;
  });
```

```js
Factory.create(AppModule, {
  multer: <multer_option>, // Please see https://github.com/expressjs/multer#multeropts
  debug: true|false
})
.then(({ app }) => {
  app.listen(8080);
})
.catch((error) => {
  throw error;
});
```

### createSocketServer(options, callback)

> Featuring the fastest and most reliable real-time engine.

| Property | Type                          | Default |
| -------- | ----------------------------- | ------- |
| options  | `Socket.ServerOptions`        | {}      |
| callback | `(io: Socket.Server) => void` | None    |

```js
Factory.createSocketServer({
  transports: ['websocket'],
  ..., // Please see: https://socket.io/docs/server-api/#new-Server-httpServer-options
}, (io) => {
  io.on('connection', (socket) => {
    console.log(`new connection: ${socket.id}`);
  });
});
```

### applyMiddlewares(middleware [, middleware...])

> Mounts the specified middleware function or functions at the root path.

| Property                     | Type                                       | Default |
|------------------------------|--------------------------------------------|---------|
| middleware [, middleware...] | `RequestHandler`                           | None    |
| middleware [, middleware...] | `{ url: string, handler: RequestHandler }` | None    |
| middleware [, middleware...] | `{ url: RegExp, handler: RequestHandler }` | None    |


```js
Factory.applyMiddlewares(
  helmet(),
  bodyParser.json(),
  bodyParser.urlencoded({ extended: false }),
  {
  url: /^\/home/,
  handler: (req, res, next) => {
    // ...

    return next();
  },
);
```

### setViewEngine(ext, fn)

> Registers the given template engine callback as ext. For more information, see [Using template engines with Express](http://expressjs.com/en/guide/using-template-engines.html).

| Property | Type                                                                                    | Default |
| -------- | --------------------------------------------------------------------------------------- | ------- |
| ext      | `String`                                                                                | None    |
| fn       | `(path: string, options: object, callback: (e: any, rendered: string) => void) => void` | None    |

```js
Factory.setViewEngine('html', swig.renderFile);
```

### setViewDir(root)

> Set directory or directories for the application's views.

| Property | Type     | Default |
| -------- | -------- | ------- |
| root     | `String` | None    |

```js
Factory.setViewDir('./views');
```

### serveStaticDir(root, options)

> Serve files in directory.

| Property | Type     | Default |
| -------- | -------- | ------- |
| root     | `String` | None    |
| options  | `Object` | {}      |

```js
Factory.serveStaticDir('./public');
```

## Example

```js
import swig from 'swig-templates';
import Factory from 'de-express';
import ServerError from 'de-express/middleware/server-error';
import NotFoundError from 'de-express/middleware/not-found-error';

const port = process.env.PORT || 8080;

const isLog = process.env.NODE_ENV !== 'production';

const bootstrap = async () => {
  const instance = await Factory.applyMiddlewares(helmet())
    .setViewEngine('html', swig.renderFile) // Optional.
    .setViewDir(resolve(process.cwd(), 'example/views')) // Optional.
    .create(AppModule, isLog);

  const { app } = instance.applyMiddlewares(ServerError(), NotFoundError());

  return app;
};

(async () => {
  const app = await bootstrap();

  await app.listen(port);

  console.log(`Server is serving on port ${port}...`);
})();
```
