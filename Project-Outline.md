# Project Outline

## App Name

TrainerLink

## Project Description

TrainerLink is an Android application that links personal trainers with their clients. A workout is developed by a trainer, and exercises with sets, reps, and weight are added to it, which is then assigned to a client. The client logs into the application, views the workouts that have been assigned and ticks off each exercise as it is completed. The trainer can then go to a client's page and view the work completed.

## Problem Addressed

Personal trainers tend to send workouts via chat apps, spreadsheets or paper. This makes plans difficult to arrange and challenging to determine whether a client has accomplished the work. TrainerLink stores the plan, the assignment and the progress in a single location that both can access at any time.

## Target Users

- Personal trainers who have multiple clients.
- Gym members who want a single location to follow their assigned workouts.

## Platform

TrainerLink is a native Android application, developed in Java. It is compatible with Android 7.0 (API 24) and above, targets API 37, developed with Android Studio, Gradle and tested on an Android Emulator.

## Front End

The interface is built with XML layouts, ViewBinding, Material Design 3 and a custom dark theme in black and gold. Screens are fragments within one main activity and a bottom navigation bar alternates between the screens. The lists are implemented with RecyclerView and the main lists also have pull to refresh. Menu varies for trainers and clients.

## Back End

- Firebase Authentication manages sign up, sign in, and password reset.
- Cloud Firestore holds the users, workouts, and the exercises within a workout.
- Only signed in users can read or write data in Firestore, and a workout can be read by its trainer and its client.
- Room keeps the data stored on the phone as well, so the app can still operate offline.
- Local notifications inform a client that there is a new workout to be performed. There is no push server, so they are displayed when the client app is open or running.

## Functionality

### Trainer

- Sign up and get an individual invite code of 6 characters.
- View a dashboard that displays number of clients and workouts.
- See and open client page with email, assigned workouts and exercise progress.
- Make, edit and delete workouts that include multiple exercises.
- Select a workout for a client from a list of clients.

### Client

- Type in the invite code to register and join a trainer.
- View a dashboard of assigned workouts, completed exercises and the latest workout.
- Open a workout and check off each exercise.
- Get notified of new workouts and turn workout notifications on or off in Settings.

Originally, the plan also involved messaging, push notifications and a history of progress screen. These were not included to allow the main functionality to be completed and tested thoroughly.

## Design and Screens

The following screenshots are from the final app in the emulator. The earlier wireframes are on the Wireframes page of this Wiki and the design principles are in the Module 4 Design Guide.

<img width="1080" height="2400" alt="Login Screen" src="https://github.com/user-attachments/assets/140e5550-145b-40fe-8671-39cbefd0acdd" />


A login screen that contains a link to reset the password.

<img width="1080" height="2400" alt="Register Screen" src="https://github.com/user-attachments/assets/cd706410-4952-422a-8cab-21abaef7a6fb" />


Registration screen where the user chooses trainer or client.

<img width="1080" height="2400" alt="Trainer Dashbaord" src="https://github.com/user-attachments/assets/9f1715ca-b775-404d-bfdb-5998cd78025d" />


Trainer dashboard with the client and workout totals.

<img width="1080" height="2400" alt="Invite Code" src="https://github.com/user-attachments/assets/679908f3-9815-43a5-931d-982f239cac89" />


Clients tab with the list of clients and the invite code.

<img width="1080" height="2400" alt="Client Detail Screen" src="https://github.com/user-attachments/assets/ac4a0b74-20ce-41e0-a47e-210947260f59" />


Client detail page with exercise progress for each workout.

<img width="1080" height="2400" alt="Create workout Screen" src="https://github.com/user-attachments/assets/5c026bf4-aae5-4ee1-881e-381e5ced40d0" />


Create workout screen including exercises, sets, reps, and weight.

<img width="1080" height="2400" alt="Trainer Wokrout List" src="https://github.com/user-attachments/assets/ad62eb8b-0450-4d60-8476-d36402563293" />


List of all the workouts the trainer has put together.
<img width="1080" height="2400" alt="Client Dashboard" src="https://github.com/user-attachments/assets/5b77cedb-937a-41ea-ba01-99b1166eba4f" />



Client dashboard showing totals of assigned and completed work.

<img width="1080" height="2400" alt="Client Workout Detail" src="https://github.com/user-attachments/assets/9a768b07-2cd2-45f5-9fcf-878f2cd3f91a" />


Workout detail screen where the client ticks off exercises.

<img width="1080" height="2400" alt="Notification" src="https://github.com/user-attachments/assets/4ccdd2c4-fafa-4e52-86d9-e7eb36f09f27" />


Local notification of a newly assigned workout.

<img width="1080" height="2400" alt="Settings screen" src="https://github.com/user-attachments/assets/797b0790-c57f-42b9-b9e5-c39c7ba4d19f" />


Settings screen with the notification switch.

## Project Links

- GitHub repository: https://github.com/Alialsulaiti150/TrainerLink
- README: https://github.com/Alialsulaiti150/TrainerLink#readme

## Version Changelog

### Version 0.1 (Module 1 to Module 4)

- Created the GitHub repository, wireframes, Module 1 Blog, and Module 4 Design Guide
- Set up the GitHub Wiki

### Version 0.2 (Module 5)

- Added the Module 5 SQLite Guide, first README and this Project Outline
- Planned the integration with Firebase

### Version 0.3 (Module 6 to Module 7)

- Began working on the app in Java language
- Built login, registration, dashboards, and workout screens
- Used Cloud Firestore with a Room cache instead of the intended Realtime Database
- Added an invite code to connect a client to a trainer

### Version 1.0 (Module 8, Final)

- Fixed notifications, such as the Android 13 permission request
- Added the client detail screen for trainers
- Changed the test mode Firestore rules to appropriate security rules
- Tried out the primary flows on the emulator
- Updated README and this Project Outline to reflect the completed app
- Created a debug APK to send for submission