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
  Arc masterArc2 = new Arc( sally.uid,"Clean house",description: "It must be very clean");
  Arc masterArc3 = new Arc( sally.uid,"Do Hw",description:"Do homework for cs298");
  Arc masterArc4 = new Arc( sally.uid,"Wash Dishes",description:"Do the dishes before mom gets home");
  
  Arc subArc1 = new Arc( sally.uid,"Add Node.js Modules",description:"Add all needed node.js modules to the package.json folder", parentArc: masterArc1.aid);
  Arc subArc2 = new Arc( sally.uid,"Add authentication",description:"Add Passport.js local authentication method", parentArc: masterArc1.aid);
  Arc subArc3 = new Arc( sally.uid,"Create Database connection",description:"Use pg-promise module to create connection pool", parentArc: masterArc1.aid);
  
  Arc subArc4 = new Arc( sally.uid,"Add pg-promise module",description:"Add pg-promise module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc5 = new Arc( sally.uid,"Add passport.js module",description:"Add passport.js module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc6 = new Arc( sally.uid,"Add logger module",description:"Add logger module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc7 = new Arc( sally.uid,"Add bcrypt.js module",description:"Add bcrypt.js module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc8 = new Arc( sally.uid,"Add express module",description:"Add express module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc9 = new Arc( sally.uid,"Add uniqid module",description:"Add uniqid module to the package.json and npm install", parentArc: subArc1.aid);

  //ensure out of order additions works by making the object creation after and also insertion after
  Arc masterArc5 = new Arc( sally.uid,"Walk Dog",description:"Walk the Dog at 9, 12, 3, 6, and before bed every day");
  Arc subArc10 = new Arc( sally.uid,"Add bootstrap module",description:"Add bootstrap module to the package.json and npm install", parentArc: subArc1.aid);
  Arc subArc11 = new Arc( sally.uid,"Add error logging to code",description:"Add error logging to catch and write errors to the error", parentArc: masterArc1.aid);
  Arc subArc12 = new Arc( sally.uid,"Create database tables",description:"Create physical schema for PostgreSQL database", parentArc: masterArc1.aid);
  
  Task task1 = new Task(masterArc1.aid, "create base files");
  Task task2 = new Task(masterArc1.aid, "Download Node.js", description: "Download node.js and ensure npm install works");
  Task task3 = new Task(masterArc1.aid, "Present introductory website", description: "Present website ideas to coworkers", location: "work", dueDate: "9/18/2019");
  await db.insertUser(sally);
  await db.insertArc(masterArc1);
  await db.insertArc(masterArc2);
  await db.insertArc(masterArc3);
  await db.insertArc(masterArc4);
  await db.insertArc(subArc1);
  await db.insertArc(subArc2);
  await db.insertArc(subArc3);
  await db.insertArc(subArc4);
  await db.insertArc(subArc5);
  await db.insertArc(subArc6);
  await db.insertArc(subArc7);
  await db.insertArc(subArc8);
  await db.insertArc(subArc9);
  await db.insertArc(masterArc5);
  await db.insertArc(subArc10);
  await db.insertArc(subArc11);
  await db.insertArc(subArc12);
  await db.insertTask(task1);
  await db.insertTask(task2);
  await db.insertTask(task3);

  
  
  db.close();
}
```