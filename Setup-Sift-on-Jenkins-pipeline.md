


# #1. Environment

1. Jenkins environment
1. AWS EC2 nodes
1. Android, Android Studio
1. Genymotion simulators
1. Firebase Distribution

# #2. Youtube Config Instructions

https://www.youtube.com/playlist?list=PL0NKQzzeSJhZk3c9t5YH_b6d3q2NRqszY 


# #3. Pre-requirements


## #3.1. CI/CD pipeline setup


### #3.1.1. Data storage

1. All github repositories with
* Application(s)
* Sift
2. Create separate github user for Jenkins if needed for each repository
* Github guide https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account
* Git repository and Jenkins job guide https://www.thegeekstuff.com/2016/10/jenkins-git-setup/ 

### #3.1.2. Links for documentation

1. Create AWS ec2 instance with Jenkins:[ https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/](https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/)
1. Install «git» plugin for manipulations with git in pipeline:https://plugins.jenkins.io/git/ 
1. Install «Docker Pipeline» plugin for work with docker images: 
https://plugins.jenkins.io/docker-workflow/
1. Install credentials binding plugin: https://plugins.jenkins.io/credentials-binding/
1. Create empty Jenkins pipeline. guide:[ https://www.jenkins.io/doc/book/pipeline/getting-started/](https://www.jenkins.io/doc/book/pipeline/getting-started/)
1. Go to pipeline settings

### #3.1.3. General CI/CD setup

* general section setup:
![Jenkins General setup](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.1.1.3%20General%20CI:CD%20setup_1.png)
* parameterized build is optional parameter in current pipeline it used for change git branch
![Jenkins General setup](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.1.1.3%20General%20CI:CD%20setup_2.png)

### #3.1.4. Triggers

* Build triggers setup:
![Jenkins Triggers setup](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.1.1.4.%20Triggers.png)
* SCM is scheduler with parameters used for scan git repository changes

### #3.1.5. Common scheme of pipeline

Pipeline build makes in docker image: https://hub.docker.com/layers/circleci/android/api-30-node/images/sha256-72b42617e2d6fc7d263c66a5611f3a45c83d40f09f5ee9d2ba54cc0239bfacec?context=explore

Pipeline has 6 stages: 
![Jenkins Pipeline stages](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.1.1.5.%20Common%20scheme%20of%20pipeline.png)

1. Checkout: get data from app and sift repositories. [#3.2.1. Checkout](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#321-checkout)
1. Build App: build app apk and test appl. [#3.2.2. Build App](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#322-build-app)
1. Build Sift: build sift utility.  [#3.3 Sift nodes in pipeline](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#33-sift-nodes-in-pipeline)
1. Test: run tests with genymotion emulators. [#3.4. Test nodes and runs in pipeline](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#34-test-nodes-and-runs-in-pipeline)
1. Publish: send build result to firebase. [#3.5. Deployment in pipeline](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#35-deployment-in-pipeline)
1. Post Actions: add test report to jenkins. [#3.6. Report artifacts in pipeline](https://github.com/engeniousio/sift-android/wiki/Setup-Sift-on-Jenkins-pipeline#36-report-artifacts-in-pipeline)

Pipeline code https://docs.google.com/document/d/10eYb_ra8cLm1R2mOIsEPnzuoJk014AmTUNwGmy6G8i8/edit?usp=sharing


## #3.2. Applications builds in pipeline


### #3.2.1. Checkout

Get app repository and sift repository source code:
* Credentials guide: https://www.jenkins.io/doc/book/using/using-credentials/

```
   stage('Checkout') {
      steps {
        checkout([
            $class: 'GitSCM',
            branches: [
                [name: params.commitId]
            ], 
            doGenerateSubmoduleConfigurations: false, extensions: [], 
            submoduleCfg: [], 
            userRemoteConfigs:
            [
                [credentialsId: 'f6dbea2c-d1e0-42a7-80de-227db9a69f23', url: 'https://github.com/engeniousio/fitness-android.git']
            ]
        ])
        checkout([
            $class: 'GitSCM', 
            branches: [
                [name: 'origin/master']
            ], 
            doGenerateSubmoduleConfigurations: false, extensions: [], 
            submoduleCfg: [], 
            extensions: [[$class: 'RelativeTargetDirectory', relativeTargetDir: 'sift-android']],
            userRemoteConfigs: 
            [
                [credentialsId: 'f6dbea2c-d1e0-42a7-80de-227db9a69f23', url: 'https://github.com/engeniousio/sift-android.git']
            ]
        ])
      }
    }
```


### #3.2.2. Build App

Build main app apk and test app apk. They signed with app key.
* Credentials guide: https://www.jenkins.io/doc/book/using/using-credentials/

```
 stage('Build App') {
        steps {
            timeout(time: 30, unit: 'MINUTES') {
              withCredentials([
                file(credentialsId: 'SHAPELY_APP_DEV_KEY_STORE', variable: 'debugkeystore')]) {
                    sh "cp \$debugkeystore ~/.android/debug.keystore"
                    script {
                        sh "./gradlew assembleDebug"
                        sh "./gradlew assembleAndroidTest"
                    }
                }
            }
        }
    }
```



## #3.3. Sift nodes in pipeline

Build android sift to separate folder:

```
stage('Build Sift') {
      steps {
        timeout(time: 30, unit: 'MINUTES') {
            script {
                sh '''      
                    cd sift-android
                    ./gradlew installDist
                    cd ..
                '''
            }
        }
      }
    }
```


## #3.4. Test nodes and runs in pipeline

Setup nodes

Genymotion: 
* AWS setup guide: https://docs.genymotion.com/paas/02_Getting_Started/021_AWS/


Setup pipeline

Connect genymotion emulators to docker image.Run sift and app tests.
* Ip addresses with port in adb connect used as device ids in sift config.

```
 stage('Test') {
      steps {
        timeout(time: 120, unit: 'MINUTES') {
            script {
                sh "adb connect 172.31.22.113"   
                sh "adb connect 172.31.18.239"   
                sh "./sift-android/runner/build/install/sift/bin/sift config run -c sift/config.json"   
            }
        }
      }
```

## #3.5. Deployment in pipeline

Setup nodes

Firebase
* Distribute Android apps to testers guide: https://firebase.google.com/docs/app-distribution/android/distribute-gradle?apptype=apk 


Setup pipeline


Publish build android app to firebase with change log

```
stage('Publish') {
      steps {
        timeout(time: 30, unit: 'MINUTES') {
          withCredentials([
            file(credentialsId: 'android-engenious-fitness', variable: 'FIREBASE_DISTRIBUTION_CREDENTIALS')]) {
                script {
                    passedBuilds = []
                    lastSuccessfulBuild(passedBuilds, currentBuild);
                    def changeLog = "This changelog is generated by Jenkins\n" + getChangeLog(passedBuilds)
                    echo "changeLog ${changeLog}"
                    writeFile file: 'temp_changelog.txt', text: changeLog
        
                    sh "./gradlew appDistributionUploadDebug"   
                }
          }
        }
      }
    }
```


## #3.6. Report artifacts in pipeline

Save tests run report to jenkins as artifact.
Jenkins artifact guide: https://www.jenkins.io/doc/pipeline/tour/tests-and-artifacts/

```
post {
        // only triggered when blue or green sign
        success {
             dir('reports') {
                archiveArtifacts artifacts: '**'
            }
            notifyBuild('SUCCESSFUL')
        }
        // triggered when red sign
        failure {
          dir('reports') {
            archiveArtifacts artifacts: '**'
          }
          notifyBuild('FAILURE')
        }
    }
```


# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests

Run options: 
* Build will be triggered by schedule after new changes in repository
* Start build manually with “parameterized build” option
![Manually build](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.2.2.%20Run%20of%20tests_1.png)

Running process:
![Running process](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.2.2.%20Run%20of%20tests_2.png)


## #4.3. Test results

To get test results need to click to finished or failed build and go to build Artifacts link:

Builds list:
![Builds list](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.2.3.%20Test%20results_1.png)

Artifacts link:
![Artifacts link](https://github.com/engeniousio/sift-android/blob/production/wiki-images/%235.2.3.%20Test%20results_2.png)

After opening it in the browser or upload zip archive with all files and open them locally.













