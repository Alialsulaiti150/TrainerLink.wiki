# Module 5 SQLite Guide

## What is SQLite?

SQLite is a small database engine that is included in the Android OS. SQLite does not need to have special servers since all the data is stored in one file. Therefore, SQLite is considered a simple option for mobile apps development. Furthermore, since the SQLite database engine is on every Android phone, developers only need to use the already installed SQLite, which does not take much time or effort (Android Developers, n.d.).

## How SQLite Works in Android

When using SQLite in an Android application, there are three main components to work with.

**Contract Class**
A contract class is a normal Java or Kotlin class that specifies the structure of your database. It provides the names of the tables and the columns as constants. This is useful because if ever you need to rename a column, you only change the name in one place, and the rest of the app is updated.

**SQLiteOpenHelper**
Android offers a helper class, SQLiteOpenHelper, to help you create and update your database. It has two significant methods. The onCreate method is called when the database is created for the first time, and it's here that you can write the SQL command to create your tables. The onUpgrade method will be called when the version number of the database changes, and this is where you perform any changes that you make to the database, such as adding a new column or removing an old table.

**CRUD Operations**
The acronym CRUD is used to represent Create, Read, Update, and Delete. These are the four simple things that you do with any database.

To insert (create) data, pack the data you want to save into a ContentValues object and call the insert method on the database.

The query method returns a Cursor object to read data. The Cursor allows you to scroll through each row of results, one at a time, and retrieve the values you need.

You can update data by using ContentValues once again with the new values and providing a WHERE clause to indicate which row to update.

The delete method is used to remove data by passing a WHERE condition to identify the rows to delete.

## Room: The Modern Approach

Google has recently advised to replace raw SQLite code with the Room Persistence Library. Room is built on top of SQLite and takes care of many of the repetitive tasks for you. It includes annotations in your code that specify the database, tables and queries, and it validates your SQL at compile time and catches errors before your app is even running. If you're working with a local database on Android for a new project, you should use Room.

## Choosing the Right Database

Not all apps need to use SQLite. These are the things you should consider when choosing a database for your project:

1. What is the type of data? Is it tabular (rows and columns) or more flexible (such as JSON documents)?
2. Data size: What amount of data will your app locally store?
3. Speed and scale: Will the app require thousands of reads and writes per second?
4. Security: Is the data to be encrypted or protected by access controls?
5. Platform support: Does the database support both Android and iOS?
6. Syncing: Does the app require data to be synced between devices and/or to the cloud?

If you need to store things locally on a single device, then SQLite (via Room) is typically the best choice. In cases where apps require cloud syncing, real time updates, or multi platform support, Firebase Realtime Database, Cloud Firestore, or MongoDB are more popular options (Saxena, 2023).

## SQLite and Digital Forensics

A cool thing about SQLite is the importance it plays in digital forensics. Call logs, text messages, contacts, browser history and app data are some of the most important data stored on an Android phone, which are all stored in SQLite databases. Such files are retrieved from a device during a legal investigation by forensic investigators. If a user removes data from an SQLite database, the space is freed but the data is not immediately removed. This can lead to the ability to recover deleted messages, photos, and other information until it is overwritten by new data (Hoog, 2011).

## Wireframe Connection

Wireframes can be useful when creating screens for displaying data from a database, as they can help you plan the layout before you start coding. For instance, if you have a screen that displays all clients in TrainerLink, it would retrieve each client record from the database and display it in a scrollable list. The wireframe for that screen corresponds directly to a query to the database: one row in the list corresponds to one row in the clients table. Considering the database and the wireframe together ensures that the screen displays only the data that the user will need and not any more.