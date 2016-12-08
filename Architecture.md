Welcome to the architecture page of the Student-Life-Management project.

#Document scope

This document contains the overview of the architecture of the SensorSiesta project example project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

#Process topology

The following diagram lays out the process topology of the project:

![Process Architecture](https://github.com/mrmime95/Student-Life-Management-Project/blob/dev/other/architecture/pt.png)

##Processes

The project consists of the following processes:

###Backend 
- Google's Firebase, manages noSQL database in the cloud, data is synced across all clients in realtime, and remains available when the app goes offline.

###Mobile client 
- An Android app as client, displaying information from the Firebase.

##Communication between processes

The processes communicate using the following protocols:

* Mobile client can reach Firebase with Firebase Android API from client side code.

#Components

The following diagram presents the main components per process:

![Components](https://github.com/mrmime95/Student-Life-Management-Project/blob/dev/other/architecture/ac_mvc.png)

##The components' descriptions:

* Mobile client:
 * View - Activities, Fragments; xml files witch will present datas on the screen
 * ViewModel - 
 * Controller - performs calls to Firebase to manage ViewModel and View.

* Firebase:
 * Storage - provides secure file uploads and downloads for your Firebase apps, regardless of network quality.
 * Database - Firebase provides a realtime database and backend as a service. The service provides application developers an API that allows application data to be synchronized across clients and stored on Firebase's cloud.
 * Authentication - is a service that can authenticate users using only client-side code.

#Significant decisions
1. Use Firebase for the backend  and database.
2. Use git as version control system.
3. Host code open-source on gitHub.
4. Use material design for appearance/style.
5. The minimal android version: 5.0
6. Use android support v7 library
