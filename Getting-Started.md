#### 1. [Flutter Environment Setup](https://flutter.dev/docs/get-started/install)

> **Note**: Flutter sdk version `3.3.8` is recommended to run project

#### 2. Clone the repo

```sh
$ git clone https://github.com/TheAlphamerc/flutter_twitter_clone.git
$ cd flutter_twitter_clone/
```

#### 3. Setup the firebase app

1. You'll need to create a Firebase instance. Follow the instructions at https://console.firebase.google.com.
2. Once your Firebase instance is created, you'll need to enable Google authentication.

* Go to the Firebase Console for your new instance.
* Click "Authentication" in the left-hand menu
* Click the "sign-in method" tab
* Click "Google" and enable it
* Click "Email/Password" and enable it

3. Enable the Firebase Database
* Go to the Firebase Console
* Click "Database" in the left-hand menu
* Click the "Create Database" button
* It will prompt you to set up, rules, for the sake of simplicity, let us choose test mode, for now.
* On the next screen select any of the locations you prefer.

4. (skip if not running on Android)

* Create an app within your Firebase instance for Android, with package name > `com.thealphamerc.flutter_twitter_clone_dev`
* Run the following command to get your SHA-1 key:

```
keytool -exportcert -list -v \
-alias androiddebugkey -keystore ~/.android/debug.keystore
```

* In the Firebase console, in the settings of your Android app, add your SHA-1 key by clicking "Add Fingerprint".


5. Enable firebase storage (otherwise storing images will not work)
6. Add "FcmServerKey" to Firebase Remote Config
   Follow below steps to get FCM server key.
* Open your project in firebase.
* Click on gear icon in sidebar. A popup will open then click on` project settings`
<img width="496" alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://user-images.githubusercontent.com/37103237/80966654-8a6b0580-8e32-11ea-98e5-0b63d9941e5e.png">

* Open `Cloud messaging` tab
<img width="1079" alt="Screenshot 2020-05-04 at 6 02 00 PM" src="https://user-images.githubusercontent.com/37103237/80966704-a2db2000-8e32-11ea-92b2-d7c4e000e83e.png">

* You can get FCM server key from there
<img width="1484" alt="Screenshot 2020-05-04 at 6 02 18 PM" src="https://user-images.githubusercontent.com/37103237/80966746-b71f1d00-8e32-11ea-988f-fde0a5e35438.png">
 

* Go to firebase remote config
* Create parameter with name `FcmServerKey` 
* Add below json to default value field.

 
```json
     {
          "key": "FCM server key here"
     } 
```

Check below firebase config screenshot

<img width="1245" alt="Screenshot 2020-05-04 at 5 18 04 PM" src="https://user-images.githubusercontent.com/37103237/80962801-5a6c3400-8e2b-11ea-933c-fa2673f4b2e4.png">

7 Add another parameter in remote config to get the latest app version and supported builds
> This step is optional for development mode. 
* Open `Remote Config` section in fireabse.
* Add `supportedBuild`  as parameter key and below JSON in Default value.
* Copy app version and build no. from pubspec.yaml 
 
<img width="711" alt="Screenshot 2022-02-15 at 6 04 15 PM" src="https://user-images.githubusercontent.com/37103237/154063327-f9a52403-33d9-4bbb-b30f-2f2fbbf35a72.png">

Replace `<App version>` and `<Build no.>` in below JSON content with actual value and add this in default value field as per below screenshot.

 ``` json
  {
    "name":"<App Version>",
    "versions":[<Build no.>]
   }
```
![Screenshot 2022-02-15 at 5 56 48 PM](https://user-images.githubusercontent.com/37103237/154062509-206d9f90-1aa0-4f46-8d28-13a4a1c7ff60.png)


 After adding `supportedBuild` key click on Publish Change button


* Download google-services.json 
* place `google-services.json` into `/android/app/`.

7. (skip if not running on iOS)

* Create an app within your Firebase instance for iOS, with your app package name
* Follow instructions to download GoogleService-Info.plist
* Open XCode, right click the Runner folder, select the "Add Files to 'Runner'" menu, and select the GoogleService-Info.plist file to add it to /ios/Runner in XCode
* Open /ios/Runner/Info.plist in a text editor. Locate the CFBundleURLSchemes key. The second item in the array value of this key is specific to the Firebase instance. Replace it with the value for REVERSED_CLIENT_ID from GoogleService-Info.plist