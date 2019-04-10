This main method is used to create sample data in the database. Ensure database is emptied before running this. If you need database to persist make sure there is no collisions. If you run this twice it should work but it will look like data is duplicated. 

```dart
import 'src/model/arc.dart';
import 'src/model/task.dart';
import 'src/model/user.dart';
import 'src/util/databaseHelper.dart';

void main () async {

  var db = new DatabaseHelper();

  User sally = new User("sally", "seashells", "this@that.com");
  Arc masterArc1 = new Arc( sally.uid,"Create Node.js Project", description: "Make a cool Node.JS server");
  Arc masterArc2 = new Arc( sally.uid,"clean house",description: "It must be very clean");
  Arc masterArc3 = new Arc( sally.uid,"Do Hw",description:"Do homework for cs298");
  Arc masterArc4 = new Arc( sally.uid,"Wash Dishes",description:"Do the dishes before mom gets home");
  Arc subArc1 = new Arc( sally.uid,"Add Node.js Modules",description:"Add all needed node.js modules to the package.json folder", parentArc: masterArc1.aid);
  Arc subArc2 = new Arc( sally.uid,"Add authentication",description:"Add Passport.js local authentication method", parentArc: masterArc1.aid);
  Arc subArc3 = new Arc( sally.uid,"Create Database connection",description:"Use pg-promise module to create connection pool", parentArc: masterArc1.aid);
  Task cleanOffice = new Task(masterArc1.aid, "create base files");
  await db.insertUser(sally);
  await db.insertArc(masterArc1);
  await db.insertArc(masterArc2);
  await db.insertArc(masterArc3);
  await db.insertArc(masterArc4);
  await db.insertArc(subArc1);
  await db.insertArc(subArc2);
  await db.insertArc(subArc3);
  await db.insertTask(cleanOffice);
  
  db.close();
}
```