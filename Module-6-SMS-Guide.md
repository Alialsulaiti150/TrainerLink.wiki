# Module 6 SMS Guide

## What is SMS?

SMS is an acronym for Short Message Service. It allows a cell phone to send short text messages to any other cell phone that can receive SMS (Google Developer Training, n.d.). Test an app on a phone that can send texts, otherwise it cannot send texts (App Development, 2018).

## Two methods to send a text in Android Studio

Start with the simplest approach and then move to the second.

### Way 1: Open the phone's messaging app

Your app can open the messaging application and fill in the message beforehand. The user can edit the message and press send. To fill in the phone number too, add it as the intent's data (Abbas, 2017). According to TutorialsPoint (n.d.), the basic code is like this:

```java
Intent sendIntent = new Intent(Intent.ACTION_VIEW);
sendIntent.putExtra("sms_body", "default content");
sendIntent.setType("vnd.android-dir/mms-sms");
startActivity(sendIntent);
```

### Way 2: Send the text directly from your app

Follow these steps.

1. Add the SEND_SMS permission to your AndroidManifest.xml file (TutorialsPoint, n.d.).
2. Get the SmsManager and call the sendTextMessage method with the phone number and the message (TutorialsPoint, n.d.).
3. If the app is running, on Android 6.0 and above, check for the permission and ask the user for it. If the user responds "no", then disable the send button (App Development, 2018).

```xml
<uses-permission android:name="android.permission.SEND_SMS" />
```

```java
SmsManager smsManager = SmsManager.getDefault();
smsManager.sendTextMessage("phoneNo", null, "sms message", null, null);
```

## Determine whether a text was sent

You can pass a PendingIntent to the sendTextMessage method. Then register a BroadcastReceiver to check the result. If it is OK, display a Toast message "SMS sent." Otherwise, display a Toast message that it has failed (Abbas, 2017).

## Receive texts

To receive texts, include the RECEIVE_SMS permission and create a BroadcastReceiver. Read the pdus array from the intent extras, and change each element to an SmsMessage in the onReceive method. That gives you the sender and the message content (Abbas, 2017).

## Follow the same concept in MIT App Inventor

The same idea can be made in MIT App Inventor without writing a single line of code, using blocks. Follow these steps.

1. Create a new project in MIT App Inventor.
2. In the Designer, add a Text Box for the phone number, a Text Box for the message, a Button, a Label, and a Texting component. The Texting component isn't shown on screen.
3. In the Blocks editor, create a Button.Click event.
4. In it, set Texting1.PhoneNumber to the number text box and set Texting1.Message to the message text box.
5. Then call Texting1.SendMessage. The texting tutorial does it this way, by setting those two properties first, then calling SendMessage (MIT App Inventor, n.d.-e).
6. Label it so that the user knows that the message has been sent.
7. Try it on a cell phone that can send texts. The tutorial for Google Voice shows how to send a text message using Wifi (MIT App Inventor, n.d.-c).

To receive texts, use the Texting1.MessageReceived event. It runs when the phone receives a text message and gives you the phone number of the sender and the text message itself (MIT App Inventor, n.d.-a).

## Write numbers and messages into a database

An application that provides text messaging should keep a record of the messages. The following are the columns in a good table: id, phone number, message, time sent, status.

Use the SQLite steps in the Module 5 SQLite Guide in Android Studio. For every text that is sent, create a ContentValues object with the values and use insert. To show the history on a screen, run a query and read the rows with a Cursor.

Use the TinyDB component in MIT App Inventor. It saves data to the phone, so that the app can remember it (MIT App Inventor, n.d.-d). Instead, TinyWebDB stores data on the Web, but the default service is shared by everyone using App Inventor and contains only 1000 entries, so use it only for practice (MIT App Inventor, n.d.-b).

## Tips for good design

* Ask clearly and give reasons for the app to need it.
* Don't send too many texts.
* Avoid sending app data via SMS. Google claims that SMS was created mainly for people to send messages to one another (Google Developer Training, n.d.).

## TrainerLink connection

A trainer can send a text reminder to a client for a short workout in TrainerLink. The above message table would store each reminder and the screen would include a number box, a message box, a send button and a list of reminders.

## References

Abbas. (2017, June 19). How to handle SMS in Android development. SitePoint. https://www.sitepoint.com/how-to-handle-sms-in-android/

App development: How to make calls, send SMS, and retrieve the user's contacts. (2018, December 2). Android Authority. https://www.androidauthority.com/send-sms-messages-app-development-856280

Google Developer Training. (n.d.). SMS messages. https://google-developer-training.github.io/android-developer-phone-sms-course/Lesson%202/2_c_sms_messages.html

MIT App Inventor. (n.d.-a). Broadcast Hub. https://appinventor.mit.edu/explore/content/broadcasthub

MIT App Inventor. (n.d.-b). Creating a custom TinyWebDB service. https://ai2.appinventor.mit.edu/reference/other/tinywebdb.html

MIT App Inventor. (n.d.-c). Google Voice for texting over Wifi. https://appinventor.mit.edu/explore/content/google-voice

MIT App Inventor. (n.d.-d). Programming Unit 4. https://appinventor.mit.edu/explore/sites/all/files/teachingappcreation/unit4/ProgrammingUnit4.pdf

MIT App Inventor. (n.d.-e). TextGroup. https://appinventor.mit.edu/explore/content/textgroup

TutorialsPoint. (n.d.). Android - Sending SMS. https://www.tutorialspoint.com/android/android_sending_sms.htm