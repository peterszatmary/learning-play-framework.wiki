# Jenkins and Play!


Jenkins can be used with Play! in two ways :

* with SBT plugin
* with Play! plugin

This post will cover first possibility with SBT plugin.

## Credencials ##


* **Jenkins : download and install it.**

On my computer (Linux) : 

_ **sudo apt-get install jenkins**_

* **Jenkins : run it.**

Jenkins is just war package so you can run it with java command. You just need to find this war.

On my computer (Linux) : 

_ **java -jar /usr/share/jenkins/jenkins.war --httpPort=8888**_


## With SBT plugin ##

[external link](http://blog.xebia.com/2012/07/18/play-2-0-and-jenkins/)



### Install sbt plugin in standard way  ###

Picture under is ilustrative with gatling but the same way you can find also sbt plugin !

![gatling jenkins plugin.png](https://github.com/peterszatmary/learning-play-framework/blob/master/images/jenkins-and-play/gatling-jenkins-plugin.png)


### Configure Jenkins ###

**Manage Jenkins -> Configure System**

**Manage Jenkins -> Manage Plugins -> Available**

* jdk 8 (you must install it also in your computer)
* sbt (you must install it also in your computer : if your play development works you have it already. Just try to find it.)

![jdk8jenkins.png](https://github.com/peterszatmary/learning-play-framework/blob/master/images/jenkins-and-play/jdk8-jenkins.png)

![sbtjenkins.png](https://github.com/peterszatmary/learning-play-framework/blob/master/images/jenkins-and-play/sbt-jenkins.png)




### Create freestyle Jenkins job and configure it ###

_**New Item -> Freestyle project**_

![freestyle.png](https://github.com/peterszatmary/learning-play-framework/blob/master/images/jenkins-and-play/freestyle-jenkins.png)

Now use SBT and jdk 8 from Jenkins configuration.

Next picture is just about SBT because JDK configuration is simple. In action you can see, you can
use any combination that you need with Jenkins. On picture you can see : **clean compile and dist.**


**-Dsbt.log.noformat=true**
 flag turns off the colour formatting, making test output legible in log files. 


![sbtii.png](https://github.com/peterszatmary/learning-play-framework/blob/master/images/jenkins-and-play/result-play-jenkins.png)



### Result ###


![resultplayjenkins.png](https://bitbucket.org/repo/Xdga8g/images/747823203-resultplayjenkins.png)



