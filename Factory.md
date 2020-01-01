## APIs

### async create(module, debug)

> Map everything is defined at Module and Controller to Express application.

| Property | Type      | Default |
| -------- | --------- | ------- |
| module   | `Module`  | None    |
| debug    | `Boolean` | true    |

```js
await Factory.create(AppModule, false)
  .then(({ app }) => {
    app.listen(8080);
  })
  .catch((error) => {
    throw error;
  });
```

### applyMiddlewares(middleware [, middleware...])

> Mounts the specified middleware function or functions at the root path.

| Property                     | Type             | Default |
| ---------------------------- | ---------------- | ------- |
| middleware [, middleware...] | `RequestHandler` | None    |

```js
Factory.applyMiddlewares(
  helmet(),
  bodyParser.json(),
  bodyParser.urlencoded({ extended: false }),
);
```

### setViewEngine(ext, fn)

> Registers the given template engine callback as ext.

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
