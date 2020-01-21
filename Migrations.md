## 2.x.x
- Module:
```diff
import { Module } from 'de-express/decorator';

export default
+ @Module({
+   controllers: [<your_controller>, ...],
+   imports: [<your_module>, ...],
+ })
- @Module(<your_controllers>, ...)
class AppModule {}
```