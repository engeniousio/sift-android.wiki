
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
![Jenkins General setup](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*NuWSpuNtiyJSAywel1Yp5w.png)
* parameterized build is optional parameter in current pipeline it used for change git branch



### #3.1.5. Common scheme of pipeline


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













