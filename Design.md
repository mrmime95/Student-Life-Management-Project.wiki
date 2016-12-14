Welcome to the design page of the Student-Life-Management project.
#Document scope
This document contains the overview of the design of the Student-Life-Management-Project project. It is intended for developers and stakeholders seeking to understand the high-level structure of the project. It should provide sufficient information for an overview and for possible extensions.

#Design patterns
###Model View Controller: 
- refers to the current reigning pattern across several platforms, it’s particularly easy to set your project up in this way on Android.

###Adapter: 
- in software terms, this pattern lets two incompatible classes work together by converting the interface of a class into another interface the client expects.In our situation, we are using a subclass of RecyclerView. Adapter and implement the required methods to make everything work.

###Singleton: 
- this pattern specifies that only a single instance of a class should exist with a global point of access. We are using this pattern in connecting to our database.

#Class-level structure
###Mobile Client component's classes:
- activities, like CourseDetail and MainActivity which has a role to - show us the UI.
- models, like Course, ReminderContact and Timetable which are contains - the structures.
- database connection managers, like MyDBHandler and MyFirebaseHandler, create connection between our project and the database.

###ClassDiagram:
![ClassDiagram](https://github.com/mrmime95/Student-Life-Management-Project/blob/dev/other/design/ClassDiagram.png)

#Sequence diagram of one scenario
###Reminders
- with this we can make new, delete, list reminders of the telephone's database.
- it has 3 story on our backlog.

![Reminders](https://github.com/mrmime95/Student-Life-Management-Project/blob/dev/other/design/ScenarioOK.png)

 

