> The functions placed in `@Hooks` decorator will be executed before starting the server. And if you return something (should be json object) in hook function, it will be assigned to `Express` request.

![Hooks](https://raw.githubusercontent.com/htdangkhoa/de-express/master/arts/hooks.svg)

```js
import { Module, Hooks } from 'de-express/decorator';
import { MongoClient } from 'mongodb';

const useMongo = async () => {
  const client = await MongoClient.connect('mongodb://localhost:27017', {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  });

  console.log('Connect to DB success.');

  const db = client.db(<your_database_name>);

  const collection = db.collection(<collection_name>);

  return { collection,... }; // Use in controller: req.collection.find().toArray();
};

export default
@Hooks(useMongo) // Make sure your application is connected to the database.
@Module({
  controllers: [<your_controller>, ...],
})
class AppModule {}
```