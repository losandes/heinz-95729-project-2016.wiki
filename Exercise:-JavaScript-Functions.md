> The examples used in this exercise are derived from Addy Osmani's [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book), available online for free.

> I find it's easiest to write the code for this exercise and then execute it in the Chrome console.

The following code has a pretty serious problem. The counter variable is a global. It cannot be trusted because it can be effected by other code.

```JavaScript
var counter = 0;

var counterOperations = {
    incrementCounter: function () {
        return counter += 1;
    },
    resetCounter: function () {
      console.log( "counter value prior to reset: " + counter );
      counter = 0;
    }
}
```

1. To protect this variable, encapsulate the example in a function, named `myCounter`.
2. Make sure that the function returns the `counterOperations`.
3. Create an instance of your counter, `var counter1 = myCounter();`.
3. To validate that your code works, call `counter1.incrementCounter()` a few times, and make sure you see the number increasing.