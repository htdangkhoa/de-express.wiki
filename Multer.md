> [Multer](https://github.com/expressjs/multer) is a node.js middleware for handling `multipart/form-data`.

## Controller

```js
import { Controller, Post, Multer } from 'de-express/decorator';

@Controller('/upload')
class UploadController {
  @Post('/single')
  @Multer({ name: 'avatars' })
  uploadSingle(req, _res) {
    console.log(req.files.avatars.length);

    return { avatars: req.files.avatars };
  }

  @Post('/multiple')
  @Multer({ name: 'avatars', maxCount: 2 })
  uploadMultiple(req, _res) {
    console.log(req.files.avatars.length);

    return { avatars: req.files.avatars };
  }
}

export default UploadController;
```

## App

```js
const { app } = await Factory.create(<your_module>, {
  multer: <multer_options>,
});
```