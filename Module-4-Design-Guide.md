# Module 4 Design Guide

## Why app design matters

Babich (2018) gives six main pieces of Android design advice.

- Understand Google's visual language for Android, Material Design.
- Create a clear visual hierarchy, making the important information stand out.
- Avoid teaching new controls to users by using common system patterns.
- Make the app accessible, including good text contrast for low vision users.
- Support multiple screen sizes by using dp instead of pixels.
- Prototype and test early, because a first design is rarely perfect.

## The who, what, when, where, how, and why

Google's conversation design guide asks who the users are, what they want, and what situation they are in (Google, n.d.-b). These develop into 6 questions, which are displayed below for TrainerLink.

- The who is the users, in this case, personal trainers and their clients.
- The what is the tasks that the app performs, like logging in and checking on clients.
- The when and where are the moments the app is used, such as at the gym or at home.
- The how is the manner of tapping, scrolling, and navigating between screens.
- The why is the value the app provides, in this case, time-saving and connecting trainers and clients.

## Google conversation design topics

The site organizes its topics into six areas which each play a role (Google, n.d.-b).

- Order of the process: Deciding whether conversation fits, gathering requirements, creating a persona, writing sample dialogs and testing and iterating and designing for the long tail, scaling, and supporting users in finding the app. It remains flexible and the long tail step plans for errors and unusual paths.
- The style guide keeps language, capitalization and punctuation consistent throughout the messages.
- The building blocks include common elements like account linking, discovery, helpers, notifications, and transactions.
- The conversational components are the small elements in each message, including acknowledgements, apologies, commands, confirmations, discourse markers, earcons, endings, errors, greetings, informational statements, questions, suggestions and chips.
- The visual components include customization, basic cards, browsing carousels, carousels, lists, media responses and tables.
- Design for multiple devices is an explanation of how to make one design scale to multiple screens.

## Interactive Canvas guidelines and walkthrough

The guidelines state that the conversation should be designed first and then the screen (Google, n.d.-c). The main path should be accessible via speech alone, and with transcripts when the voice is turned off. Voice responses must be brief, layouts must be compatible with all screens and orientations, and content on the screen should be clear with important information not in the bottom. It is also important that the errors are dealt with visually on screen. There's no way to store data locally or display pop ups, and a 56 dp mobile header shouldn't block anything important.

The sample walkthrough creates a word guessing game called Snow Pal (Google, n.d.-a).

1. Clone the starter, create a Game Actions project, deploy the web app to Firebase, and add the address and project ID of the project.
2. Post the first Canvas response (must contain the web address).
3. Implement the guess feature, where the webhook communicates to the web app whether the letter was correct or incorrect.
4. Add win, lose, and play again, where the Play Again button uses sendTextQuery to trigger the same action as speaking.

The screen is displayed on the web app, the conversational action understands the user, and the logic is executed by the webhook. Once the user says something, the action sends a Canvas response, onUpdate is called, and the screen changes. TrainerLink is split in a similar way, into screens, Android code, and Firebase.

## Wireframes

A wireframe is a basic sketch of the application's structure, layouts, and screen flow created using simple lines and boxes to enable the team to talk about the design without considering the expense. It can be used to allow a team to review the design at an early stage, test how users move through screens and identify issues before coding (Snow, 2020). Low fidelity wireframes can be drawn on paper and contain only the basic layout, whereas high fidelity wireframes are usually digital and contain more detail. My TrainerLink wireframes for Login, Sign Up and Trainer Dashboard are available on the Wireframes page: https://github.com/Alialsulaiti150/TrainerLink/wiki/Wireframes

Babich (2018) advises to focus on content and eliminate decoration, so a wireframe should display the hierarchy of each screen. Google suggests that you test sample dialogs with a person who is not familiar with the project before coding (Google, n.d.-b), and paper wireframes can be tested in the same way.

## Menus and navigation

Android has three different types of menus (Android Developers, n.d.). The options menu contains actions for the entire application, the context menu appears when the user taps and holds on an item, and the popup menu presents additional actions that are related to a single view.

Mystery meat navigation, as described by Yu Siang (2017), means buttons that lack any description of their function. Icons can be easily misinterpreted, so navigation icons must have text labels, which wireframes can catch.

## Digital infrastructure considerations

Aravamudhan (2020) provides a list of ten factors to consider when undertaking a digital project and the paper concentrates on Amazon Web Services. They are continuous improvement, serverless, loose coupling, planning for failure, letting go of your own servers (managed services), monitoring, security (access denied by default), logging for compliance, cost optimization, and wise load balancing.

TrainerLink is already using Firebase, which is a managed service, and therefore already adheres to the recommendation of letting go of running servers. Security and failure concepts still apply to how it handles client data.

## References

Android Developers. (n.d.). Add menus. https://developer.android.com/develop/ui/views/components/menus

Aravamudhan, S. (2020, April). 10 key digital infrastructure considerations. Cognizant. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Babich, N. (2018, April 30). The beginner's guide to Android app design. Mockplus. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.-a). Build an Interactive Canvas Action for Google Assistant with Actions Builder. Google for Developers. https://developers.google.com/assistant/interactivecanvas/sample-walkthrough

Google. (n.d.-b). Conversation design. Google for Developers. https://developers.google.com/assistant/conversation-design/welcome

Google. (n.d.-c). Design guidelines. Google for Developers. https://developers.google.com/assistant/interactivecanvas/design

Snow. (2020, September 30). A complete beginner's guide to mobile app wireframing. Mockplus. https://www.mockplus.com/blog/post/mobile-app-wireframing-guide

Yu Siang, T. (2017). Material design and the mystery meat navigation problem. freeCodeCamp. https://www.freecodecamp.org/news/material-design-and-the-mystery-meat-navigation-problem-65425fb5b52e