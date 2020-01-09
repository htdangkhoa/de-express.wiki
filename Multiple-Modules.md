## Module 1

```js
import { Module } from 'de-express/decorator';

export default
@Module(<your_controllers>) // Ex: @Module(A, B, C,...)
class AppModule1 {}
```

## Module 2

```js
import { Module } from 'de-express/decorator';

export default
@Module(<your_controllers>) // Ex: @Module(A, B, C,...)
class AppModule2 {}
```

## Factory

```js
import Express from 'express';
import Factory from 'de-express';
import Module1 from './module1';
import Module2 from './module2';

const bootstrap = async () => {
  const application = Express();

  const { app: app1 } = await Factory.create(Module1);

  const { app: app2 } = await Factory.create(Module2);

  application.use(app1);
  application.use(app2);

  return application;
};

(async () => {
  const server = await bootstrap();

  await server.listen(port);
})();
```