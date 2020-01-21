> Returns the rendered HTML of a view via the callback function. It accepts an optional parameter that is an object containing local variables for the view. It is like [res.render()](http://expressjs.com/en/5x/api.html#res.render), except it cannot send the rendered view to the client on its own.

## Controller

```js
import { Get, Render, Controller } from 'de-express/decorator';

@Controller('/')
class ViewController {
  @Get('/home')
  @Render('index')
  renderHome() {}

  @Get('/home-with-message')
  @Render('index')
  renderHomeWithMessage() {
    return { foo: 'bar' };
  }
}

export default ViewController;
```

## AppModule

```js
import { Module } from 'de-express/decorator';

export default
@Module({
  controllers: [ViewController],
})
class AppModule {}
```

## Factory

```js
import swig from 'swig-templates';

Factory.setViewEngine('html', swig.renderFile) // Please see: https://github.com/htdangkhoa/de-express/wiki/Factory#setviewengineext-fn
  .setViewDir('./views')
  .create(AppModule, true|false) // Enable log.
  .then(({ app }) => {
    app.listen(8080);
  })
  .catch((error) => {
    throw error;
  });
```