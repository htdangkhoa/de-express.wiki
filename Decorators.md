### Get(path)

> Express Get method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Get('/')
get(req, res) {
  // Doing something...
}
```

### Post(path)

> Express Post method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Post('/')
post(req, res) {
  // Doing something...
}
```

### Put(path)

> Express Put method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Put('/')
put(req, res) {
  // Doing something...
}
```

### Delete(path)

> Express Delete method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Delete('/')
delete(req, res) {
  // Doing something...
}
```

### Patch(path)

> Express Patch method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Patch('/')
patch(req, res) {
  // Doing something...
}
```

### All(path)

> Express All method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@All('/')
all(req, res) {
  // Doing something...
}
```

### Options(path)

> Express Options method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Options('/')
options(req, res) {
  // Doing something...
}
```

### Head(path)

> Express Head method.

| Property | Type     | Default |
| -------- | -------- | ------- |
| path     | `String` | '/'     |

```js
@Head('/')
head(req, res) {
  // Doing something...
}
```

### Redirect(url, statusCode)

> Redirect to other URL.

| Property   | Type     | Default |
| ---------- | -------- | ------- |
| url        | `String` | None    |
| statusCode | `Number` | 301     |

```js
@Redirect('http://google.com')
redirect(req, res) {
  // Doing something...
}
```

### StatusCode(statusCode)

> Set status code for response.

| Property   | Type     | Default |
| ---------- | -------- | ------- |
| statusCode | `Number` | 200     |

```js
@StatusCode(202)
statusCode(req, res) {
  // Doing something...
}
```

### Header(header)

> Set header for response.

| Property | Type     | Default |
| -------- | -------- | ------- |
| header   | `Object` | None    |

```js
@Header({
  ping: 'pong',
  foo: 'bar',
})
header(req, res) {
  // Doing something...
}
```

### Render(viewName)

> Render html view to client.

| Property | Type     | Default |
| -------- | -------- | ------- |
| viewName | `String` | None    |

```js
@Render('index')
render(req, res) {
  // Doing something...
}
```

### Interceptors(function [, function...])

> List of function will be executed or also transform to new data before it is sent to client side.

| Property                 | Type       | Default |
| ------------------------ | ---------- | ------- |
| function [, function...] | `function` | None    |

```js
@Interceptors(
  (req, data) => {
    console.log('test...');
  }
)
interceptors(req, res) {
  // Doing something...
}
```

### Controller(prefix)

> Controller is responsible for handling incoming requests and returning responses to the client.

| Property | Type     | Default |
| -------- | -------- | ------- |
| prefix   | `String` | ''      |

```js
@Controller('/user')
class UserController {}
```

### Module(controller, [, controller...])

> Module as an Express application. It'll map all paths and method are defined in controllers to Express application.

| Property                      | Type         | Default |
| ----------------------------- | ------------ | ------- |
| controller, [, controller...] | `Controller` | None    |

```js
@Module(UserController)
class AppModule {}
```

### Hooks(function [, function...])

> List of function will be executed before starting the server.

| Property                 | Type       | Default |
| ------------------------ | ---------- | ------- |
| function [, function...] | `function` | ''      |

```js
@Module(UserController)
@Hooks(() => {
  console.log('test hook...');
})
class AppModule {}
```
