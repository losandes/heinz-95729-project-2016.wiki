> The examples used in this exercise are derived from Addy Osmani's [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book), available online for free.

> I find it's easiest to write the code for this exercise and then execute it in the Chrome console.

The following code has a pretty serious problem. The counter variable is a global. It cannot be trusted because it can be affected by other code.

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
3. To validate that your code works, execute this test:

```JavaScript
(function () {
    var reps = 5, i, lastRep, myIncrementor = myCounter();

    myIncrementor.resetCounter();

    for (i = 0; i < reps; i += 1) {
        lastRep = myIncrementor.incrementCounter();
    }

    console.log('myIncrementor, when it is reset and incrementCounter is called a given number of times, it should increment the count the number of times requested');
    console.log('expected', reps);
    console.log('actual', lastRep);
    console.log('test passed?', reps === lastRep);
}());
```
