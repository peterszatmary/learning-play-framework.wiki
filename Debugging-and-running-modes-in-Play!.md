# Debugging and running modes in Play!

We need 

* configure Intelijj Idea
* run debugg in console

## Configuration of Intelijj Idea


_Go to Edit > configurations_ 

![debugging in play!](https://github.com/peterszatmary/learning-play-framework/blob/master/images/debugging/debug-play-1.png)


_Add new Configuration > Remote_


![debugging in play!](https://github.com/peterszatmary/learning-play-framework/blob/master/images/debugging/debug-play-2.png)


Settings:

Transport:Socket 

Debugger mode: Attach

Host:localhost

Port:9999


![debugging in play!](https://github.com/peterszatmary/learning-play-framework/blob/master/images/debugging/debug-play-3.png)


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
