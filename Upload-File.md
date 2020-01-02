> [Multer](https://github.com/expressjs/multer) is a node.js middleware for handling `multipart/form-data`.

## Controller

```js
import { Controller, Post, UploadFile, UploadFiles, Multer } from 'de-express/decorator';

@Controller('/upload')
class UploadController {
  @Post('/single')
  @UploadFile('avatar') // See: https://github.com/expressjs/multer#singlefieldname
  uploadSingle(req, _res) {
    console.log(req.file);

    return { avatar: req.file };
  }

  @Post('/multiple')
  @UploadFiles('avatars', 2) // See: https://github.com/expressjs/multer#arrayfieldname-maxcount
  uploadMultiple(req, _res) {
    console.log(req.files.length);

    return { avatars: req.files };
  }

  @Post('/multiple-fields')
  @Multer({ name: 'images', maxCount: 1 }) // See: https://github.com/expressjs/multer#fieldsfields
  uploadMultipleFields(req, _res) {
    console.log(req.files);

    return { files: req.files };
  }
}

export default UploadController;
```

## App

```js
const { app } = await Factory.create(<your_module>, {
  multer: <multer_options>, // See: https://github.com/expressjs/multer#multeropts
});
```