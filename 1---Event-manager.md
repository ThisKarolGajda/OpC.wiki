With the creation of this plugin, we intended to make life easier that's why you don't have to worry at all about registering listeners or doing some other crap with events. <br>
**Our OpEvent manager class will do everything *(most)* for you done.**

In order to register an event you need call one of the static methods in OpEvent.class.

### Using default register
You can simply do this and you will create a listener which will execute code in lambda.
```
OpEvent.registerEvent(AsyncPlayerChatEvent.class, e -> {
  //code goes here!!!
});
```

**Of course you can change event class and use it as a normal consumer.**

### Using register with EventPriority
If you are also greedy you can use this method which changes the event priority
```
OpEvent.registerEvent(AsyncPlayerChatEvent.class, EventPriority.LOW, e -> {});
```

And that's all! As I said, you don't need to worry about registering your listener instance, we do it for you!