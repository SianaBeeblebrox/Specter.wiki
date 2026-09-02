# Overview
# Built-In Events
+ `'premain'` - Fired once after loading all scripts right before starting target program
  + **Parameters:**
    + `java.lang.instrument.Instrumentation`
  + **Expected Return Value:** None
+ `'main'` - Fired at the very start of each `public static void main(String args[])` found in target program
  + **Parameters:**
    + `java.lang.Class<?>` - The class containing the main method that triggered the event
    + `java.lang.String[]` - The `args` from the calling method
  + **Expected Return Value:** None

# Custom Events
Custom events may be dispatched by calling `Specter.EVENT_BUS.dispatch('event_name', ...args)`.

# Notes
+ Events listeners for an event are run on the thread that called `dispatch()`.
+ Adding an event listener using `on()` returns an event listener handle with a `remove()` method that can be used to deregister an event listener.
+ For more details, see the [Javadoc].(https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/EventBus.java).