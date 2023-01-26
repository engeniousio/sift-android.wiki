
# #1. Environment

1. Local PC of SDET
1. Linux/Windows, Android Studio
1. Android emulators and devices


# #2. Links

YouTube TODO add link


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
1. Create JSON file - config.json. Example of setup config.json:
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
2. Parameters of sift<br/>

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

## #3.4. Setup test nodes



# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests


## #4.3. Test results











