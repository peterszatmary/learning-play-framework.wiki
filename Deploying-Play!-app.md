# Deploying Play! app

** Deployment **

- Play! is full stack framework so play dont need any application server or servlet container.
- Play! supports SSL since 2.1. Recommended in production: let your proxy handle it not play.
- if you want deploy to application server : [play-war-plugin](https://github.com/play2war/play2-war-plugin) -> layer between servlet API and application. creates war of course.
- proxies : HAProxy, [Nginx](http://wiki.nginx.org/Main) (look very good, event drivent no thread driven, also ised by linkedin), Apache.
- **Nginx** : is a free, opensource high performance HTTP server and reverse proxy and IMPA/POP3 proxy server. Was written to adres C10k problem. Can does load balancing when you have multiple instances. Multiple instances are needed when you want offer near to 100 uptime.
- Play needs proxy because on Unix machines 80 is priviledged port and play cant bind to it.
- deploying to cloud str.269 Heroku.
- ./activator stage (creates all jars and start script) , ./activator dist (creates also zip file with all in it)
- after stage command you have also docs : target/universal/stage/share
- **environments : ** include "something" in conf/application.conf. Conf file can ahve multiple same key value pair. the the next overrides the last one.
- ** packaging: ** use sbt plugin *sbt-native-packager* creates native packages for OS X, Windows, Linux ... 
- [Deployment story 1](http://betacs.pro/blog/2013/08/03/deploying-play-apps/)



** How to deploy **

- be sure that your app dont use port 9000
- run ./activator stage
- target/universal/stage/bin/{name-of-your-app} script (also bat is here) -Dhttp.port=XXXX
- chmod 777 this run script
- delete RUNNING_PID if exist. app checks it and than tell you if app is running.
- ** our app has 67 MB (to much !!!)** is here lib dir. i can imagine that this libs can be present on server hust once. I dont have time to check it.
- stage and dist dont work on WIndows ??