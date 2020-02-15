> `de-express` is a simple way to use [express](http://expressjs.com/) with ES6 decorators.

## Install

```bash
$ yarn add -D @babel/cli @babel/core @babel/node @babel/preset-env @babel/plugin-transform-runtime
# npm install --save-dev @babel/cli @babel/core @babel/node @babel/preset-env @babel/plugin-transform-runtime

$ yarn add -D @babel/plugin-proposal-decorators @babel/plugin-proposal-class-properties
# or npm install --save-dev @babel/plugin-proposal-decorators @babel/plugin-proposal-class-properties

$ yarn add de-express
# or npm install de-express
```

## .babelrc

```json
{
  "presets": ["@babel/env"],
  "plugins": [
    "@babel/transform-runtime",
    ["@babel/plugin-proposal-decorators", { "legacy": true }],
    ["@babel/proposal-class-properties", { "legacy": true }]
  ]
}
```

## Working flow

![Lifecycle](https://raw.githubusercontent.com/htdangkhoa/de-express/master/arts/lifecycle.svg)

## Getting Started

- [Structure](https://github.com/htdangkhoa/de-express/wiki/Structure)
- [Controller](https://github.com/htdangkhoa/de-express/wiki/Controller)
- [Module](https://github.com/htdangkhoa/de-express/wiki/Module)
- [Factory](https://github.com/htdangkhoa/de-express/wiki/Factory)
- [Decorators](https://github.com/htdangkhoa/de-express/wiki/Decorators)
- [Example](https://github.com/htdangkhoa/de-express/wiki/Example)

## Advance usage

- [Multiple Modules](https://github.com/htdangkhoa/de-express/wiki/Multiple-Modules)
- [Interceptors](https://github.com/htdangkhoa/de-express/wiki/Interceptors)
- [Hooks](https://github.com/htdangkhoa/de-express/wiki/Hooks)
- [Render](https://github.com/htdangkhoa/de-express/wiki/Render)
- [Upload File](https://github.com/htdangkhoa/de-express/wiki/Upload-File)
- [Middlewares](https://github.com/htdangkhoa/de-express/wiki/Middlewares)
- [Socket.io](https://github.com/htdangkhoa/de-express/wiki/Socket.io)

## Migrations

- [Migrations](https://github.com/htdangkhoa/de-express/wiki/Migrations)