> Module as an Express application. It'll map all paths and method are defined in controllers to Express application.

```js
import { Module } from 'de-express/decorator';

export default
@Module(<your_controllers>) // Ex: @Module(A, B, C,...)
class AppModule {}
```