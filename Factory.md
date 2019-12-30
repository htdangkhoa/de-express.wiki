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