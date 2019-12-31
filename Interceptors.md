> The functions placed in `@Interceptors` decorator will be executed or also transform to new data before it is sent to client side.

![Interceptors](https://raw.githubusercontent.com/htdangkhoa/de-express/master/arts/interceptors.svg)

```js
import { Controller, Get, Interceptors } from 'de-express/decorator';

@Controller()
class ExampleController {
  @Get('/transform')
  @Interceptors(
    (req, data) => data, // Interceptor 1.
    (req, data) => ({ oldData: data, newData: { ping: 'pong' } }), // Interceptor 2.
  )
  transformDataWithInterceptor() {
    return { foo: 'bar' };
  }
}

export default ExampleController;

/**
 * You'll see the response is:
 * {
 *    "oldData": { "foo": "bar" },
 *    "newData": { "ping": "pong" }
 * }
 * 
 * instead of
 * 
 * { "foo": "bar" }
 */
```