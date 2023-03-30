# **Getting started**

Start by visiting [**Build Android app under test**](https://www.google.com) to learn how to integrate SIFT into your project:
* Setup build of application apk
* Setup build of autotests apk
* Build apk files app and autotests
* Setup SIFT node(s)
* Setup SIFT repository
* Setup the build
* Setup the config
* Parameters of SIFT
* Setup test nodes
* How to add an emulator to SDK
* How to add the device to SDK
* How to set up SSH key

Then find out how to [run the tests](https://www.google.com).

Collect the tests run results by visiting [View Results](https://www.google.com) section.

For more help and examples, watch [video tutorials](https://www.google.com).


## Environment

SIFT is a native solution, which means you use the same tech stack as you do while creating your app. 

Programing language - Kotlin.

Development environment - Mac/Linux/Windows PC, Android Studio, Android emulator and/or physical device.

Tip

In case you’re missing Android Studio, SDK, go to https://developer.android.com/studio

Also, [watch our video tutorial](https://youtu.be/beWpAk5zeKM)

# [**Build Android app under test**](https://www.youtube.com/watch?v=H7Ol4Uwvux8&list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw&index=2)
[Watch video tutorial](https://youtu.be/H7Ol4Uwvux8)

## **Setup build of application apk**
1. Open a project with an application you want to test. You will need to create debug apk of the application and an android test apk.
2. Debug apk must have dependency:
In **build.gradle** file project level -<br/>
`repositories {
mavenCentral()
maven { url "https://jitpack.io" }
}`<br/>
In **build.gradle** file app level -<br/>
`dependencies { 
androidTestImplementation 'com.github.engeniousio.sift-android:ondevice:1.0.0 
}`
3. To find out how to add a dependency, please follow the link below:
<br/>https://developer.android.com/studio/build/dependencies


## **Setup build of autotests apk**
1. All android test must rune with **Rule ScreenshotOnFailureRule** - `import io.engenious.sift.ondevice.ScreenshotOnFailureRule`
2. To find out how to add a rule to the android test, please follow the link below: <br/>https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/rules


## **Build apk files app and  autotests:**
1. To create debug apk you need to open _Terminal_ and launch command `./gradlew assembleDebug`
<br/>Alternatively, you may use the Gradle section in Andriod Studio to run further commands as _assembleDebug/assembleAndroidTest/_ and others according to the workflow.
2. After this is done, find apk under _/your_project/app/build/outputs/apk/debug/_
3. Next create android test apk: open _Terminal_ and launch command `./gradlew assembleAndroidTest`
4. After the task is done, find apk under _/your_project/app/build/outputs/apk/androidTest/_
5. To learn how to create apk from the command line, please follow the link below:
<br/>https://developer.android.com/studio/build/building-cmdline


Alternatively, we can run tasks from the _Run Anything_ window. In the **Gradle** tool window, on the toolbar, click **Execute Gradle Task**. In the _Run Anything_ window, start typing the task name you want to execute. 

# [**Setup sift node(s)**](https://www.youtube.com/watch?v=MkyCop47q38&list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw&index=3)

[Watch video tutorial](https://youtu.be/MkyCop47q38)
## **Sift repository**
1. First, copy the _sift-android_ repository URL: 
<br/>https://github.com/engeniousio/sift-android
2. Copy the git URL of the project, open _Android Studio_ and click - _File -> New -> Project_ from version control -> paste URL - **Clone**


## **Setup build**
1. Make sure you point to the "production" default branch
2. Open _Terminal_ -> launch command `./gradlew installDist`
3. Now you should have a new file **SIFT** in _your_project/runner/build/install/sift/bin/sift_
4. Please copy the setup config below to **config.json** file


## **Setup config**
Create JSON file - config.json. Example of setup config.json:
```JSON5
{
 "appPackage": "/Users/user/projects/sift/apks/debugApk.apk",
 "testPackage": "/Users/user/projects/sift/apks/adnroidTest.apk",
 "outputDirectoryPath": "/Users/user/projects/sift/reports/",
 "globalRetryLimit": 1,
 "testRetryLimit": 1,
 "testsExecutionTimeout": 120,
 "reportTitle": "Title",
 "reportSubtitle": "Report subtitle",
 "nodes": [
   {
     "name": "Node-1",
     "host": "127.0.0.1",
     "port": 22,
     "deploymentPath": "",
     "UDID": {
       "devices": ["device ID"],
       "simulators": ["simulator ID"]
     },
     "androidSdkPath": "/Users/user/Library/Android/sdk",
     "environmentVariables": {},
     "authorization": {
       "type": "0",
       "data": {
         "username": "",
         "password": null,
         "privateKey": null,
         "publicKey": null,
         "passphrase": null
       }
     }
   }
 ],
 "tests": [
    "io.test.app.package/TestsClass#testNameInClass"
 ]
}
```


## **Parameters of sift**


### **1. Scope of Sift**


Field | Description |
--- | --- |
appPackage | path to the APK of the application under test |
testPackage | path to the test APK (the androidTest one) |
outputDirectoryPath | path to the directory where tests results will be collected |
globalRetryLimit | attempts for retry for all tests in a run |
testRetryLimit | attempts for retry for one test in case of fail |
testsExecutionTimeout | max test timeout |
reportTitle | Local HTML report title |
reportSubtitle | Local HTML report subtitle, optional |
nodes | array of nodes with connected devices |
tests | identifiers of tests to be included in a test run. Example - `"io.test.app/TestsClass#testNameInClass"` (We can use the command **`sift config list -c config.json`** to list test identifiers, describe in [Print all tests from the test APK](https://github.com/engeniousio/sift-android/wiki/SIFT-Android-Local-Set-Up#print-all-tests-from-the-test-apk)) |

### **2. Scope of tests**


Field | Description |
--- | --- |
io.test.app | Package classes with android tests |
/DemoTests | Class name with tests |
#demoInClass | Test name in Class |
\*/\* | All tests from apk |
io.test.app/* | All tests from Classes in Package |
io.test.app/DemoTests#* | All tests from one Class |

### **3. Scope of nodes(devices/emulators)**


Field | Description |
--- | --- |
name | Node name, default |
host | Node IP address, Localhost has always the IP address 127.0.0.1. For remote nodes use the ip address of the remote machine |
port | Node port, 22 - for SSH connection |
deploymentPath | Path where all necessary stuff will be stored on the node  Sift creates copies of test runners on every node and keeps and uses them from this folder |
UDID | UIIDs of devices and emulators, can be null |
androidSdkPath | Path where Android SDK stored |
environmentVariables | additional JUnitRunner parameters passed to tests https://developer.android.com/reference/androidx/test/runner/AndroidJUnitRunner |
authorization | authorization used for connecting Orchestrator to nodes(Optional in local mode) |

### **4. Scope of authorization(Optional in local mode)**


Field | Description |
--- | --- |
type | Type of network authorization with node. This is enum can have this options: <br/>'0' - PrivateKey, <br/>'1' - PrivateKeyComplex(not implemented yet), <br/>'2' - Password(not implemented yet), <br/>'3' - Agent(not implemented yet) |
data | Data of authorization(Path to SSH path to SSH key/certificate, SSH password, SSH passphrase, name of device(user)) |


# [**Setup test nodes**](https://www.youtube.com/watch?v=J5cNlkXiZn0&list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw&index=4)

[Watch video tutorial](https://youtu.be/J5cNlkXiZn0)

To run SIFT, you need at least one connected device or emulator. All devices or emulators you enter in the config file(serial ids) must be online.


## **How to add emulator to SDK**


To add and run Android Virtual Device (AVD) in Android Studio, please follow the link below:
<br/>https://developer.android.com/studio/run/managing-avds


## **How to add device to SDK**


To connect real devices to Android Studio, follow the link below: 
<br/>https://developer.android.com/studio/run/device

Collect and set device/emulator ids - From AndroidStudio Terminal run command `./gradlew adb devices`.


## **For remote nodes you need to set up SSH key:**


1. Username: Name of the machine. For Mac /Users/user_name/ where user_name is the machine username.
1. Path to private key: Your SIFT machine will connect to the node via ssh. Please provide the absolute path on the SIFT machine to a valid ssh private key which will be used for establishing a connection. By default, it's located in _/Users/user_name/.ssh/id_rsa_, where **user_name** is your machine username.
1. Check SSH exist:
<br/>https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys
1. Generate SSH if needed following these instructions:
<br/>https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


# [**Run The Tests**](https://www.youtube.com/watch?v=eQqrkGd0QQg&list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw&index=5)

[Watch video tutorial](https://youtu.be/eQqrkGd0QQg)

First, you need to assure that all the requirements from previous sections are met.

SIFT can run two commands in local mode:


## **Print all tests from the test APK**


1. Run command from Terminal: `sift config list -c config.json`
1. To call commands, you need to enter the full path to SIFT file and to the config file from where now. E.g., if you are in _your_project_ folder: _runner/build/install/sift/bin/sift config run -c configs_folder/config.json_
1. Result - list of test names in logs. Results will be, e.g., 
<br/>_io.package.app.screentests/SomeTestsClass#testName1_ 
<br/>_io.package.app.screentests/SomeTestsClass#testName2_


## **Run tests**


1. Run command from Terminal: `sift config run -c config.json`
1. To call commands, you need to enter the full path to sift file and to config file from where now. E.g. if you in your_project folder runner/build/install/sift/bin/sift config run -c configs_folder/config.json
1. Results will be collected in _outputDirectoryPath_ from **config file**


# [**View Results**](https://www.youtube.com/watch?v=NRBalBHud48&list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw&index=6)

[Watch video tutorial](https://youtu.be/NRBalBHud48)

Results of tests run will be collected in outputDirectoryPath from the config file of SIFT.


Field | Description |
--- | --- |
geometryStrategy | Information about device/emulator. |
html | Index.html - report with results of tests, logs and screenshots of failed tests. Open this file from the browser. |
logcat | Logs from device/emulator of test run |
logcat_json | Logs from device/emulator of test run in json |
screenrecord | Video of tests run |
screenshots | Screenshots from failed tests |
summary | Full run info in json |
tests | xml files from everyone test(device, logs, result) |












