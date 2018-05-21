In the BitBrawl competition, we disallow you from using `System.out` because we use **stdout** to communicate with the game engine. Instead, you should log messages using the provided logger. The logger is provided with the [`JavaController.getLogger`](http://www.bitbrawl.org/doc/org/bitbrawl/foodfight/controller/JavaController.html#getLogger--) method. This means that if you're logging from within your main `Controller` class, logging is as simple as calling `getLogger().info("Hello, World!")`

You can also feel free to use the other logging methods to indicate a problem, like `getLogger().warning("Uh oh")`. If you want to log an exception, you can use the [`log(Level, String, Throwable)`](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html#log-java.util.logging.Level-java.lang.String-java.lang.Throwable-) method, as in:
```java
try {
	doSomething();
} catch (IllegalStateException e) {
	getLogger().log(Level.WARNING, "Unable to do something", e);
}
```

You can also use the version of [`log`](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html#log-java.util.logging.Level-java.lang.String-java.lang.Object-) that lets you print objects, as in `getLogger().log(Level.INFO, "My location is {0}", player.getLocation())`.

Note that logging from another class may be more difficult. You would have to pass the logger object to the other class in some way.