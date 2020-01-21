## Module 1

```js
import { Module } from 'de-express/decorator';

export default
@Module({
  controllers: [<your_controller>, ...],
})
class AppModule1 {}
```

## Module 2

```js
import { Module } from 'de-express/decorator';

export default
@Module({
  controllers: [<your_controller>, ...],
  imports: [AppModule1],
})
class AppModule2 {}
```

## Factory

```js
import Factory from 'de-express';
import Module2 from './module2';

const bootstrap = async () => {
  const { app } = await Factory.create(Module2);

  return app;
};

(async () => {
  const server = await bootstrap();

  await server.listen(port);
})();
```