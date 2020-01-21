> See: https://github.com/htdangkhoa/de-express/tree/master/example

## example.controller.js

```js
import { Get } from 'de-express/decorator';

class ExampleController {
  @Get()
  async greeting() {
    return { message: 'Hello world!!!' };
  }
}

export default ExampleController;
```

## example.module.js

```js
import { Module } from 'de-express/decorator';
import ExampleController from './example.controller';

export default
@Module({
  controllers: [ExampleController],
})
class ExampleModule {}
```

## App

```js
import Factory from 'de-express';
import ServerError from 'de-express/middleware/server-error';
import NotFoundError from 'de-express/middleware/not-found-error';
import ExampleModule from './example.module';

const port = process.env.PORT || 8080;

const isLog = process.env.NODE_ENV !== 'production';

const bootstrap = async () => {
  const { app } = await Factory.applyMiddlewares(
    bodyParser.json(),
    bodyParser.urlencoded({ extended: true })
  ).create(ExampleModule, isLog);

  return app;
};

(async () => {
  const app = await bootstrap();

  app.listen(8080, () => {
    console.log(`Server is serving on port 8080...`);
  });
})(); // => Server is serving on port 8080...
```