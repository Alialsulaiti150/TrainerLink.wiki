# Getting Started with Android App Development: Business Ideas, MIT App Inventor, Android Studio, and GitHub

Making an Android application requires more than simply code. There is also a business reason, the right tools and a place to store your work. This tutorial tells you about innovation, MIT App Inventor, Android Studio and the Android SDK, GitHub, and my opinion about local and cloud apps.

## Part 1: Why Business Innovation Matters in App Design

All great apps begin with a problem to be solved. Innovation is providing something new or better than what people use today, a new way to do something, another option or an extension of something. The main purpose of my term app, TrainerLink, is to be an alternative to texting and spreadsheets for personal trainers and their clients, and it also extends the tools that trainers already use.

Today, most applications are designed to connect to the internet for updating information, notifying users or loading content. A couple of simple programs, including a calculator or a flashlight, require no connection. Therefore the decision of whether an app stays on the phone, in the cloud or both must be made early by a developer.

## Part 2: Build Your First App with MIT App Inventor

MIT App Inventor allows you to drag blocks to put together an Android application in your web browser. These steps are based on the TalkToMe tutorial, which will cause a phone to "talk" when you tap a button (MIT App Inventor, n.d.).

1. Go to ai2.appinventor.mit.edu, sign in with a Google account, and create a new project called TalkToMe with no spaces.
2. Drag a Button from the Palette to the Viewer in the Designer.
3. Install the MIT AI2 Companion app on your phone, choose AI Companion in the Connect menu, and scan the QR code while your phone and computer are on the same network.
4. In the Properties pane, set the text in the button to Talk To Me, and drag a TextToSpeech component from the Media drawer and drop it onto the Viewer.
5. Select Blocks, drag out when Button1.Click, and place call TextToSpeech1.Speak inside it, then plug in a text block with a short phrase written in it.
6. Press the button on your phone with the volume up, and your phone should read the phrase.

If you don't have an Android phone, the on screen emulator works, too (MIT App Inventor, n.d.).

## Part 3: Install Android Studio and the Android SDK on Windows

Android Studio is the main application that lets you create full applications for the Android platform, while the Android SDK is a set of tools that allow Android Studio to build applications for each version of the Android platform. These are the default steps that I used on my own Windows computer.

Check first that your computer meets the requirements (Android Developers, n.d.-a). You need 64 bit Windows 10, 8 GB of RAM, and 8 GB of free disk space, or 16 GB of each if you want to use the emulator. The emulator also needs virtualization turned on in the BIOS, and the screen should be at least 1280 x 800.

1. Download the Windows installer from developer.android.com/studio, double click it, and go through the installation screens using the default settings (Android Developers, n.d.-a).
2. Open Android Studio, select New Project, then select the Phone and Tablet tab, finally select Empty Activity and click Next.
3. Give the project a name, select a minimum SDK (e.g., API 24), click Finish, and wait for the build.
4. Select Tools and then SDK Manager. Click on the SDK Platforms tab and tick the version of Android you wish to install. Under the SDK Tools tab, select the latest Build Tools version for that Android version, and click OK (Android Developers, n.d.-b).
5. Select Tools and then Device Manager, click the plus button, choose Phone, select a model such as the Pixel 6, and click Next. Select a system image, download it if needed, and click Next, then leave the default name and click Finish (Android Developers, n.d.-c).
6. Click on your virtual device in the toolbar and click Run. Your app is visible on the screen when your emulator starts up, which means that your first app is running (Android Developers, n.d.-c).

## Part 4: Keep Your Work on GitHub

Your project is stored online on GitHub, all changes are tracked, and you can write about your work. A repository is the project folder, a branch is a safe copy for testing changes, a commit is a saved change and a pull request is a request to merge your branch into the main branch (GitHub, n.d.).

1. Click on the plus sign located in the top right corner, select New repository, give it a name, enable Add a README file, and click Create repository.
2. Create a branch from the branch menu just above the file list, and edit a few lines about yourself in the README on that branch.
3. Commit changes and provide a short message describing the changes.
4. Go to the Pull requests tab and click on New pull request, select your branch and click on Create pull request.
5. Click Merge pull request and confirm the merge to include your changes in the main branch (GitHub, n.d.).

Each repository has a tab for a wiki, too, where you can write guides like this.

## Part 5: My View on Local Apps, Cloud Apps, and the Business Problem

A local app stores data locally on the phone, which means you will have it in any location but won't be able to share data between devices. A cloud app is hosted on the internet and as such is available on many devices, but it requires an internet connection. A lot of great apps use both of these approaches in the same product.

TrainerLink shows why this mix matters for real users. Workout plans are shared between trainers and clients, but gyms often lack strong signal. A cloud database like Cloud Firestore (which stores a copy on the phone and syncs later) provides a mix of local and cloud to suit this real world scenario.

The developer will need a computer system that can perform the development, a phone or emulator for testing, accounts for the tools (Google, GitHub) and time to practice to build such an app. Most importantly, the developer needs to know the business problem at hand. Trainers waste time on texts and spreadsheets, and clients forget their workouts. Having that understood makes all the choices of tools easier to explain and without it, even great code can be of no help.

## References

Android Developers. (n.d.-a). Install Android Studio. https://developer.android.com/studio/install

Android Developers. (n.d.-b). Set up the Android 15 SDK. https://developer.android.com/about/versions/15/setup-sdk

Android Developers. (n.d.-c). Run your first app on the Android Emulator. https://developer.android.com/codelabs/basic-android-kotlin-compose-emulator

GitHub. (n.d.). Hello World. GitHub Docs. https://docs.github.com/en/get-started/using-github/hello-world

MIT App Inventor. (n.d.). App Inventor beginner tutorials. https://appinventor.mit.edu/explore/sites/all/files/hourofcode/AppInventorTutorials.pdf