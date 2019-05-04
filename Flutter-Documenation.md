
This page describes all non-ui files within the flutter section of the project

 All documentation is generated with 'documentGeneratorFlutter.py' which can
be found in the docs folder

[databaseHelper.dart](#databaseHelper.dart)


# main.dart
  This file contains ArcPlanner's main method which runs the application.




# arcplanner.dart
  This file contains the ArcPlanner class, defining the screens present in 
  the application as well as setting up the Navigator that allows for screen 
  navigation within ArcPlanner.




# bloc.dart
  This file contains the implementation of the BLoC Pattern for Software Design for use with 
  Flutter. The Bloc present in this file handles data flow throughout the application.

## transformData Function
Map function that based on the given flag from stream will perform
  varying operations that return needed arcs to stream
   on given object
   stream
   the given flag
 
### Parameters
 | Parameter | Definition | 
|-|-|
| data | a map containing a flag and object |
| flag | `data` map attribute that signifies what operation to use  on given object |
| object | `data` map attribute that hold the objects to be sent by the  stream |
### Return
**return type**: dynamic  
**return**:  a list of objects. That list type and quantity is determined by  the given flag



# validators.dart
  This file defines the Validators class to be utilized from the Bloc class
   in order to validate data passed to it's streams




# date.dart
  This file contains functions that involve specifying Arcs and Tasks by their
  dueDate.




# arc.dart
  This file has the Arc class and associated functions




# task.dart
  This file has the Task class and associated functions




# user.dart
  This file has the User class and associated functions




# databaseHelper.dart
  This file the DatabaseHelper class and associated functions, which are
  used by the app to interact with the database.

## startTransaction Function
Runs the BEGIN TRANSACTION; query in the database.
 
## rollback Function
Runs the BEGIN TRANSACTION; query in the database.
 Runs the ROLLBACK; command in the database.
 
