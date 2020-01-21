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

### Multer(options [, options...])

> Accept a mix of files, specified by fields. An object with arrays of files will be stored in req.files. [See here](https://github.com/expressjs/multer#fieldsfields).

| Property               | Type     | Default |
| ---------------------- | -------- | ------- |
| options [, options...] | `Object` | []      |

```js
@Multer(
  { name: 'images', maxCount: 2 }
)
multer(req, res) {
  // Doing something...
}
```

### UploadFile(name)

> Accept a single file with the name fieldname. The single file will be stored in req.file. [See here](https://github.com/expressjs/multer#singlefieldname).

| Property | Type     | Default |
| -------- | -------- | ------- |
| name     | `String` | None    |

```js
@UploadFile('avatar')
uploadFile(req, res) {
  // Doing something...
}
```

### UploadFiles(name, maxCount)

> Accept an array of files, all with the name fieldname. Optionally error out if more than maxCount files are uploaded. The array of files will be stored in req.files. [See here](https://github.com/expressjs/multer#arrayfieldname-maxcount).

| Property | Type     | Default |
| -------- | -------- | ------- |
| name     | `String` | None    |
| maxCount | `Number` | 1       |

```js
@UploadFiles('avatars', 2)
uploadFiles(req, res) {
  // Doing something...
}
```

### Middlewares(requestHandler [, requestHandler...])

> Mounts the specified [middleware](http://expressjs.com/en/guide/using-middleware.html) function or functions at the specified path: the middleware function is executed when the base of the requested path matches path.

| Property                             | Type             | Default |
| ------------------------------------ | ---------------- | ------- |
| requestHandler [, requestHandler...] | `RequestHandler` | []      |

```js
@Middlewares(
  (req, res, next) => {
    // Middleware 1.

    return next();
  },
  (req, res, next) => {
    // Middleware 2.

    return next();
  },
)
middlewares(req, res) {
  // Doing something...
}
```

### Interceptors(function [, function...])

> List of function will be executed or also transform to new data before it is sent to client side.

| Property                 | Type       | Default |
| ------------------------ | ---------- | ------- |
| function [, function...] | `function` | []      |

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

### Controller(prefix, requestHandler [, requestHandler...])

> Controller is responsible for handling incoming requests and returning responses to the client.

| Property                             | Type             | Default |
| ------------------------------------ | ---------------- | ------- |
| prefix                               | `String`         | '/'     |
| requestHandler [, requestHandler...] | `RequestHandler` | []      |

```js
@Controller('/user', (req, res, next) => {
  // Middleware.

  return next();
})
class UserController {}
```

### Injectable()

> Injectable will make your class will be injected as a dependency.

```js
@Injectable()
class UserService {}
```

## Dependencies(service [, service...])

> Dependencies will provide all of function that you defined in your service class.

| Property               | Type      | Default |
| ---------------------- | --------- | ------- |
| service [, service...] | `Service` | []      |

```js
export default
@Controller()
@Dependencies(UserService)
class UserController {
  constructor(userService) {
    this.userService = userService;
  }
}
```

### Module({ controllers: [controller...], imports: [module...] })

> Module as an Express application. It'll map all paths and method are defined in controllers to Express application.

| Property    | Type           | Default |
| ----------- | -------------- | ------- |
| controllers | `Controller[]` | []      |
| imports     | `Module[]`     | []      |

```js
@Module({
  controllers: [UserController],
})
class AppModule {}
```

### Hooks(function [, function...])

> List of function will be executed before starting the server.

| Property                 | Type       | Default |
| ------------------------ | ---------- | ------- |
| function [, function...] | `function` | []      |

```js
@Module({
  controllers: [UserController],
})
@Hooks(() => {
  console.log('test hook...');
})
class AppModule {}
```
