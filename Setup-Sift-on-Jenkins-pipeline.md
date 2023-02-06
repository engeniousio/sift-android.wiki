
# #5. CI/CD + Sift node(s)


## #5.1. Pre-requirements


### #5.1.1. CI/CD pipeline setup


#### #5.1.1.1. Data storage

1. All github repositories with
* Application(s)
* Sift
2. Create separate github user for Jenkins if needed for each repository
* Github guide https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account
* Git repository and Jenkins job guide https://www.thegeekstuff.com/2016/10/jenkins-git-setup/ 

#### #5.1.1.2. Links for documentation

1. Create AWS ec2 instance with Jenkins:[ https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/](https://devopsarticle.com/how-to-install-jenkins-on-aws-ec2-ubuntu-20-04/)
1. Install «git» plugin for manipulations with git in pipeline:https://plugins.jenkins.io/git/ 
1. Install «Docker Pipeline» plugin for work with docker images: 
https://plugins.jenkins.io/docker-workflow/
1. Install credentials binding plugin: https://plugins.jenkins.io/credentials-binding/
1. Create empty Jenkins pipeline. guide:[ https://www.jenkins.io/doc/book/pipeline/getting-started/](https://www.jenkins.io/doc/book/pipeline/getting-started/)
1. Go to pipeline settings

#### #5.1.1.3 General CI/CD setup

* general section setup:
![Jenkins General setup](img url)
* parameterized build is optional parameter in current pipeline it used for change git branch

#### #5.1.1.4. Triggers

* Build triggers setup:
![Jenkins Triggers setup](img url)
* SCM is scheduler with parameters used for scan git repository changes

#### #5.1.1.5. Common scheme of pipeline

Pipeline build makes in docker image: https://hub.docker.com/layers/circleci/android/api-30-node/images/sha256-72b42617e2d6fc7d263c66a5611f3a45c83d40f09f5ee9d2ba54cc0239bfacec?context=explore

Pipeline has 6 stages: 


Checkout: get data from app and sift repositories. [#5.1.2.1.1 Checkout](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.hnna2vtjluaq)
Build App: build app apk and test appl. [#5.1.2.1.2 Build App](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.y7orn8lzx75q)
Build Sift: build sift utility.  [#5.1.3.1. Android](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.xms104osi2v9)
Test: run tests with genymotion emulators. [#5.1.4.1. Android](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.klrzxdlt9wb)
Publish: send build result to firebase. [#5.1.5.1. Android](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.13bddvenwpbe)
Post Actions: add test report to jenkins. [#5.1.6.1. Android](https://docs.google.com/document/d/1icsA9TksXRSeRzQkCasbct9XulfCytFlUVN649uvD0g/edit#heading=h.cyyie990670g)

Pipeline code https://docs.google.com/document/d/10eYb_ra8cLm1R2mOIsEPnzuoJk014AmTUNwGmy6G8i8/edit?usp=sharing


## #3.2. Applications builds in pipeline


## #3.3. Sift nodes in pipeline


## #3.4. Test nodes and runs in pipeline


## #3.5. Deployment in pipeline


## #3.6. Report artifacts in pipeline


# #4. Workflow


## #4.1. Environment readiness

Please check that all Pre-requirements (#3) are done


## #4.2. Run of tests


## #4.3. Test results













