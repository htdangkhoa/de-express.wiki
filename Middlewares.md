> Mounts the specified [middleware](http://expressjs.com/en/guide/using-middleware.html) function or functions at the specified path: the middleware function is executed when the base of the requested path matches path.

![middlewares](https://raw.githubusercontent.com/htdangkhoa/de-express/master/arts/middlewares.svg)

```js
import { Controller, All, Middlewares } from 'de-express/decorator';

const middlewares = [
  (req, res, next) => {
    console.log('Mid 1.');

    return next();
  },
  (req, res, next) => {
    console.log('Mid 2.');

    return next();
  },
];

@Controller('/middlewares', (req, res, next) => {
  console.log('Controller middleware.');

  return next();
})
class MiddlewareController {
  @All('/simple')
  @Middlewares(...middlewares)
  simpleMiddleware() {
    return { message: true };
  }
}

export default MiddlewareController;
```