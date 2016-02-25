# Deploying Play! app

## Deployment

- Play! is full stack framework so dont need any application server or servlet container.
- Play! supports SSL since 2.1. Recommended in production: let your proxy handle it not play.
- if you want to deploy your application to standard application server : you can use plugins. For example maven  [play-war-plugin](https://github.com/play2war/play2-war-plugin) -> create layer between Servlet API and application. Output war of course.
- proxies : HAProxy, [Nginx](http://wiki.nginx.org/Main) (look very good, event drivent no thread driven, also used by linkedin), Apache.
- **Nginx** : is a free, opensource high performance HTTP server and reverse proxy and IMPA/POP3 proxy server. Was written to address C10k problem. Can does load balancing when you have multiple instances. Multiple instances are needed when you want offer near to 100 uptime.
- Play needs proxy because on Unix machines 80 is priviledged port and play cant bind to it.
- ``` ./activator stage``` (creates all jars and start script)
- ``` ./activator dist``` (creates also zip file with all in it)
- after stage command you have also docs : target/universal/stage/share
- **Environments support** with ```include "something"``` in file **conf/application.conf** you can add to Play! app environment variables. Conf file can have multiple same key value pairs. The next one overrides the last one.
- ** packaging: ** use sbt plugin *sbt-native-packager* creates native packages for OS X, Windows, Linux ... 
- [Deployment story 1](http://betacs.pro/blog/2013/08/03/deploying-play-apps/)
- [Deploy to Cloud (Heroku)](https://github.com/peterszatmary/learning-play-framework/wiki/Deploy-Play!-application-to-Cloud-(Heroku))
- need for a reverse proxy (nginx)
- if you have more than one instance of your app, you need load balancer (nginx for example)



## How to deploy 

- be sure that your app dont use port 9000
- run ```./activator stage```
- target/universal/stage/bin/{name-of-your-app} script (also bat is here) ```-Dhttp.port=XXXX```
- ```chmod 777``` this run script
- delete RUNNING_PID if exist. Application checks it and than tell you if is running or not.
- stage and dist dont work on Windows ( Not tested by me !! )