```js
import swig from 'swig-templates';
import Factory from 'de-express';
import ServerError from 'de-express/middleware/server-error';
import NotFoundError from 'de-express/middleware/not-found-error';

const port = process.env.PORT || 8080;

const { app } = Factory.setViewEngine('html', swig.renderFile)
  .setViewDir('./views'))
  .applyMiddlewares(<express_middleware>)
  .create(<your_module>) // Ex: .create(AppModule)
  .applyMiddlewares(ServerError(), NotFoundError());

const bootstrap = () => {
  app.listen(port, () => {
    console.log(`Server is serving on port ${port}...`);
  });
};

bootstrap();
```