# Module 7 Location Guide

This tutorial will teach you about the working of location based services and networking in an Android application. It starts with the concept, then guides you through the steps to read the location of a phone in Java and ends with the basics of networking to make location useful.

## What do you mean by location-based services?

The app's feature that uses location data to tailor the app's content or actions is called LBS, or location-based services. The most common use of the location is navigation, but there are many other apps that utilize location as well, such as delivery, shopping, emergency help, and games.

## GPS is a technology that allows a phone to locate itself

Typically, a phone determines its location by using GPS satellites, cell towers, and local wireless networks (Nield, 2018). Android provides fused location provider, which provides location information to the app without the developer having to read each source individually (Android Developers, n.d.-a).

## You can add the library and permissions

The project requires the play-services-location library in the app Gradle file as the fused location provider is included in Google Play services. Use the latest version from the Android documentation.

Now add the location permissions to the manifest:

    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

Coarse location is an approximate location, and fine location is a precise location. Only use the fine permission if the feature is genuinely dependent on it (Android Developers, n.d.-b).

## Ask the user at run time

Just stating the permission is not sufficient as the user still has to agree when the app is running. On Android 12 and newer, the app will ask for an exact location, but a user can decline to share an exact location. Thus, the app should request both permissions simultaneously and still function if it can only get a rough estimate of the location (Android Developers, n.d.-b).

    ActivityResultLauncher<String[]> locationPermissionRequest =
        registerForActivityResult(new ActivityResultContracts.RequestMultiplePermissions(), result -> {
            Boolean fine = result.getOrDefault(Manifest.permission.ACCESS_FINE_LOCATION, false);
            Boolean coarse = result.getOrDefault(Manifest.permission.ACCESS_COARSE_LOCATION, false);
            if (fine != null && fine) {
                getLocation();
            } else if (coarse != null && coarse) {
                getLocation();
            }
        });

    locationPermissionRequest.launch(new String[] {
        Manifest.permission.ACCESS_FINE_LOCATION,
        Manifest.permission.ACCESS_COARSE_LOCATION
    });

## Get the last known location

The app can request the last known location from the fused location provider, when permission is granted. It's a simple request, and a great place to begin most apps. The result may be null in some cases, so it is necessary to test for this (Android Developers, n.d.-c).

    FusedLocationProviderClient fusedLocationClient =
        LocationServices.getFusedLocationProviderClient(this);

    fusedLocationClient.getLastLocation().addOnSuccessListener(this, location -> {
        if (location != null) {
            double latitude = location.getLatitude();
            double longitude = location.getLongitude();
        }
    });

If the app requires the position to be updated frequently, then the app can request updates periodically and get them back in a callback.

## Example app: Where's My Car

MIT App Inventor's Where's My Car app demonstrates the entire concept in a small application. It has three parts:

* LocationSensor reads the phone's latitude, longitude and street address.
* TinyDB remembers the spot, so it remains when the app is closed.
* ActivityStarter launches Google Maps with directions.

When parking, the user clicks Remember. Later, the Directions button creates a Google Maps link from the current location to the one saved and launches the route (MIT App Inventor, n.d.).

## Networking basics

Maps, directions, and shared addresses are all dependent on a connection, which is why location is much more useful when paired with networking. There are some rules for network code in Android:

* The permission INTERNET is required in the manifest and the permission ACCESS_NETWORK_STATE allows the app to determine the connection (Android Developers, n.d.-d).
* Network work should NOT be performed on the main thread. If an app attempts to perform network operations on the main thread, then Android throws a NetworkOnMainThreadException (Android Developers, n.d.-d).
* Traffic should be encrypted over SSL, and sensitive/personal information should be sent as sparingly as possible (Android Developers, n.d.-d).

## Describe a place using a different method

Not all locations, including parks, trails, loading bays, etc., have street addresses. The what3words system is breaking the world into 3 m squares and assigning a fixed three word address to each one. It is used by businesses for deliveries, and it can be used by emergency services to pinpoint assistance to the correct location (what3words, n.d.).

## Privacy and battery

Location is under control of the user. The main location setting can be turned off so the phone doesn't know where it is, and individual apps can be turned off as well. Despite this, in some countries the position of a phone is still shared with the first responders during an emergency call (Nield, 2018). Good apps only request the location they require and the Android documentation also recommends developers consider battery usage and background restrictions (Android Developers, n.d.-a).

## Real world uses

Store maps and delivery routing are examples of business applications of location data. According to a survey MindK cited, conducted by the Boston Consulting Group, location data can increase the average cart size for retailers by up to 15% (Ieremenko, 2018).

## Ideas for TrainerLink

At the moment, these are just ideas and not implemented in the app yet. A future version might be able to display to a client gyms close to them, or confirm that a client visited the gym for a trainer. Both will require the same permissions as outlined above and the app already has INTERNET permissions to send that data to Firestore.

## References

Android Developers. (n.d.-a). Build location-aware apps. Google. https://developer.android.com/training/location

Android Developers. (n.d.-b). Request location permissions. Google. https://developer.android.com/training/location/permissions

Android Developers. (n.d.-c). Get the last known location. Google. https://developer.android.com/guide/topics/location/strategies

Android Developers. (n.d.-d). Connect to the network. Google. https://developer.android.com/develop/connectivity/network-ops/connecting

Ieremenko, D. (2018). Geolocation app development: How to use location intelligence to improve customer experience and operations. MindK. https://www.mindk.com/blog/location-based-apps/

MIT App Inventor. (n.d.). Where's my car? Massachusetts Institute of Technology. https://appinventor.mit.edu/explore/ai2/wheres-my-car

Nield, D. (2018, September 3). How location tracking actually works on your smartphone. Gizmodo. https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441

what3words. (n.d.). About us. https://what3words.com/about