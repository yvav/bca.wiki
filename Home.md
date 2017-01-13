# Welcome to the bca wiki!

Before you start development there are some guides to configure your development environment.

1. `git clone https://github.com/yvav/bca.git`
2. `git checkout develop`
3. `npm install`

After you have installed project locally, you need to set up global environment

4. `npm i -g cordova ionic webpack gulp`
5. go to https://developer.android.com/studio/index.html and install "Android SDK" to create android environment (may take some time)
6. go to http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html and install "Java SE" to make your android emulator work

Now to watch the result of your installations

7. `ionic serve --lab` (in your console) to watch the development in your computer browser
8. `ionic platform add android` -> `ionic run android` -- lets you see your program on emulated phone or plug in your device to install it directly on it
9. `ionic platform add ios` -> `ionic build ios` -> `ionic emulate ios` -- lets you work with Mac OS (works only on Apple products) 