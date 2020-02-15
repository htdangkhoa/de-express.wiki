> App structure

```
.
├── public              # Express server static path
├── src                 # App source code
│   ├── controllers     # All of classes are integrated with @Controller decorator
│   ├── hooks           # All of functions are defined to use for @Hooks decorator
│   ├── middlewares     # All of Express middlewares
│   ├── model           # Data transfer object
│   ├── modules         # All of modules
│   ├── services        # All of classes are integrated with @Injectable decorator
│   ├── views           # All of views like: html, pug,... that you want to render to client side
│   └── index.js        # Server application
├── .env.development    # All of variables for development environment
└── .env.production     # All of variables for production environment
```