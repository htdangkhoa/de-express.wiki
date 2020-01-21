> This layer will handle logic business.

## app.service.js

```js
import { Injectable } from 'de-express/decorator';

@Injectable()
class AppService {
  helloWorld() {
    return { message: 'Hello world!!!' };
  }
}

export default AppService;
```

## general.controller.js

```js
import { Get, Controller, Dependencies } from 'de-express/decorator';

@Controller('/')
@Dependencies(AppService)
class GeneralController {
  constructor(appService) {
    this.appService = appService;
  }

  @Get()
  async greeting(req, res) {
    return this.appService.helloWorld();
  }
}

export default GeneralController;
```