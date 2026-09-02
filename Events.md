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
# Canceling Events and Returning Values