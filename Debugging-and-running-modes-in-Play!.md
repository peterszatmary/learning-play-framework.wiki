# Debugging and running modes in Play!

We need 

* configure Intelijj Idea
* run debugg in console

## Configuration of Intelijj Idea


_Go to Edit > configurations_ 


![Screenshot from 2015-09-20 11-07-38.png](https://bitbucket.org/repo/Xdga8g/images/4216347389-Screenshot%20from%202015-09-20%2011-07-38.png)


_Add new Configuration > Remote_


![Screenshot from 2015-09-20 11-07-44.png](https://bitbucket.org/repo/Xdga8g/images/1785783598-Screenshot%20from%202015-09-20%2011-07-44.png)


Settings:

Transport:Socket 

Debugger mode: Attach

Host:localhost

Port:9999


![Screenshot from 2015-09-20 11-07-50.png](https://bitbucket.org/repo/Xdga8g/images/34245307-Screenshot%20from%202015-09-20%2011-07-50.png)


## Spustenie remote debugingu v konzole: ##
**activator -jvm-debug 9999 run**

Po spustení aktivátora je potrebné spustiť remote debuging v Intelij a všetko by malo fungovať.

## Running modes

### Play 2.x - Dev Mode (browser-reload mode)

```shell
activator "run 8080"
```

### For continuous-reload mode

```shell
activator "~run 8080"
```

### Debug Mode

To run in debug mode with the http listener on port 8080, run:

```shell
activator -jvm-debug 9999 "run 8080"
```

### Prod Mode


```shell
activator "start -Dhttp.port=8080"
```

