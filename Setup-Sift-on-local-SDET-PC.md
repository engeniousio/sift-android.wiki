
# #1. Environment

1. Local PC of SDET (Mac/Linux/Windows)
1. Android Studio
1. Android emulators and devices


# #2. Youtube Config Instructions

https://www.youtube.com/playlist?list=PL0NKQzzeSJhb09SN6eBb7UNA-EM0XjYTw 


# #3. Pre-requirements


## #3.1. Setup SDK
1. Need to install Android Studio. Download and install from site: https://developer.android.com/studio
2. Java 11 required. Check the Java version from the command line in Terminal - java -version. Open Terminal from Android Studio, select View > Tool Windows > Terminal. Download and install from site if the Java version < 11: https://www.java.com/en/download/



## #3.2. Setup applications builds
### Setup build of application apk
1. Open a project with an application which you want to test. Need to create debug apk of application and android test apk. 
2. Debug apk must have dependency:
In build.gradle file project level -<br/>
`repositories {
mavenCentral()
maven { url "https://jitpack.io" }
}`<br/>
In build.gradle file app level -<br/>
`dependencies { 
androidTestImplementation 'com.github.engeniousio.sift-android:ondevice:1.0.0 
}`
3. How to add dependency - https://developer.android.com/studio/build/dependencies
### Setup build of autotests apk
1. All android test must rune with Rule ScreenshotOnFailureRule - `import io.engenious.sift.ondevice.ScreenshotOnFailureRule`
2. How to add rule to android test - https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/rules
### Build apk files app and  autotests:
1. Create debug apk - open Terminal -> launch command `./gradlew assembleDebug`
2. After task done, find apk under /your_project/app/build/outputs/apk/debug/
3. Create android test apk - open Terminal -> launch command `./gradlew assembleAndroidTest`
4. After task done, find apk under /your_project/app/build/outputs/apk/androidTest/
5. How to create apk from command line - https://developer.android.com/studio/build/building-cmdline

## #3.3. Setup sift node(s)
### Sift repository
1. Open sift-android repository - https://github.com/engeniousio/sift-android branch production.
2. Copy git URL of project, open Android Studio click - File -> New -> Project from version control -> paste URL - Clone
### Setup build
1. Open production branch
2. Open Terminal -> launch command `./gradlew installDist`
3. Now we have new file sift in your_project/runner/build/install/sift/bin/sift
4. Need to create config.json file with run settings
### Setup config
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
       "devices": ["A1NGAR1831200241"],
       "simulators": []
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
    "io.test.app/DemoTests#demoInClass"
 ]
}
```
### Parameters of sift<br/>

#### 1. Scope of Sift<br/>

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
tests | identifiers of tests to be included in a test run (use 'sift config list -c config.json' to list test identifiers) |

#### 2. Scope of tests<br/>

Field | Description |
--- | --- |
io.test.app | Package classes with android tests |
/DemoTests | Class name with tests |
#demoInClass | Test name in Class |
\*/\* | All tests from apk |
io.test.app/* | All tests from Classes in Package |
io.test.app/DemoTests#* | All tests from one Class |

#### 3. Scope of nodes(devices/emulators)<br/>

Field | Description |
--- | --- |
name | Package classes with android tests |
host | Class name with tests |
port | Test name in Class |
deploymentPath | All tests from apk |
UDID | All tests from Classes in Package |
androidSdkPath | All tests from one Class |
environmentVariables | additional JUnitRunner parameters passed to tests https://developer.android.com/reference/androidx/test/runner/AndroidJUnitRunner |
authorization | authorization used for connecting Orchestrator to nodes(Optional in local mode) |

#### 4. Scope of authorization(Optional in local mode)<br/>

Field | Description |
--- | --- |
type | Type of network authorization with node. This is enum can have this options: <br/>'0' - PrivateKey, <br/>'1' - PrivateKeyComplex(not implemented yet), <br/>'2' - Password(not implemented yet), <br/>'3' - Agent(not implemented yet) |
data | Data of authorization(Path to SSH path to SSH key/certificate, SSH password, SSH passphrase, name of device(user)) |

## #3.4. Setup test nodes

To run SIFT, you need at least one connected device or emulator. All devices or emulators that you enter in the config file(serial ids) must be online.

### How to add emulator to SDK
To add and run Android Virtual Device (AVD) in Android Studio - 
https://developer.android.com/studio/run/managing-avds

### How to add device to SDK
To connect real devices to Android Studio - https://developer.android.com/studio/run/device

Collect and set device/emulator ids - From AndroidStudio Terminal run command `./gradlew adb devices`.

### For remote nodes you need to set up SSH key:
1. Username: Name of machine. For Mac /Users/user_name/ where user_name is machine username.
1. Path to private key: Your SIFT machine is going to connect to node via ssh. Please provide the absolute path on the SIFT machine to a valid ssh private key which will be used for establishing a connection. By default it's located in /Users/user_name/.ssh/id_rsa where user_name is your machine username.
1. Check SSH exist - https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys
1. Generate SSH if need - https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests

SIFT can run two commands in local mode:

### Print all tests from the test APK
1. Run command from Terminal: `sift config list -c config.json`
1. To call commands, you need to enter the full path to sift file and to config file from where now. E.g. if you in your_project folder runner/build/install/sift/bin/sift config run -c configs_folder/config.json
1. Result - list of tests names in logs. Result will be e.g.:
io.package.app.screentests/SomeTestsClass#testName1 io.package.app.screentests/SomeTestsClass#testName2


### Run tests
1. Run command from Terminal: `sift config run -c config.json`
1. To call commands, you need to enter the full path to sift file and to config file from where now. E.g. if you in your_project folder runner/build/install/sift/bin/sift config run -c configs_folder/config.json
1. Results will be collected in outputDirectoryPath from config file


## #4.3. Test results

Results of tests run will be collected in outputDirectoryPath from the config file of Sift.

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












