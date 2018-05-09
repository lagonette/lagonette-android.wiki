# Building _La Gonette_

## Basics

_La Gonette_ uses [Gradle](http://gradle.org) to build the project and to maintain
dependencies.

## Building _La Gonette_

The following steps should help you (re)build _La Gonette_ from the command line.

1. Checkout the source somewhere on your filesystem with

        git clone https://github.com/La-Gonette/lagonette-android.git

2. Make sure you have the [Android SDK](https://developer.android.com/sdk/index.html) installed somewhere on your system.
3. Ensure that the following packages are installed from the Android SDK manager:
    * Android SDK Build Tools
    * SDK Platform
    * Android Support Repository
    * Google Repository

6. Execute Gradle:

        ./gradlew assembleDebug

Setting up a development environment
------------------------------------

[Android Studio](https://developer.android.com/sdk/installing/studio.html) is the recommended development environment.

1. Install Android Studio.
2. Make sure the "Android Support Repository" is installed in the Android Studio SDK.
3. Make sure the latest "Android SDK build-tools" is installed in the Android Studio SDK.
4. Create a new Android Studio project. from the Quickstart pannel (use File > Close Project to see it), choose "Checkout from Version Control" then "git".
5. Paste the URL for the _La Gonette_ project when prompted (https://github.com/La-Gonette/lagonette-android.git).
6. Android studio should detect the presence of a project file and ask you whether to open it. Click "yes".
7. Default config options should be good enough.
8. Project initialisation and build should proceed.

Contributing code
-----------------

Code contributions should be sent via github as pull requests, from feature branches [as explained here](https://help.github.com/articles/using-pull-requests).

You also should read our [contributing guide](https://github.com/La-Gonette/lagonette-android/wiki/Contributing)
