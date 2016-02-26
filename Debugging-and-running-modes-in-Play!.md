# Debugging and running modes in Play!

We need 

* configure Intelijj Idea
* run debugg in console

## Configuration of Intelijj Idea


_Go to Edit > configurations_ 

![debugging in play!](https://github.com/peterszatmary/just-like-that/blob/master/images/learning-play/debugging/debug-play-1.png)


_Add new Configuration > Remote_


![debugging in play!](https://github.com/peterszatmary/just-like-that/blob/master/images/learning-play/debugging/debug-play-2.png)


![debugging in play!](https://github.com/peterszatmary/just-like-that/blob/master/images/learning-play/debugging/debug-play-3.png)


## Remote debugging in console: ##

```shell
activator -jvm-debug 9999 run
```

After running the activator is important to run remote debugging  Intelijj.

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
activator "stage -Dhttp.port=8080"
```
