Building on the [last exercise](https://github.com/losandes/Heinz95729/wiki/Exercise:-JavaScript-Functions), try implementing the module pattern in several different ways:

### IIFE
> Also See _5. Immediately-invoked Function Expressions (IIFE)s_, in [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book)

By converting the function into an IIFE, it will become immediately, and globally available.

1. Wrap the function in round brackets `()`, and add another pair of round brackets immediately after the closing curly bracket, inside the other round brackets (i.e. `(function () {}())`). Set the value of this IIFE to a variable called `myIncrementor`.
2. To validate that your code works, execute the following test:

```JavaScript
(function () {
    var reps = 5, i, lastRep;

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

### Hilary Module
That's great, but `myIncrementor` is in the global scope, `Window`. Any other code can just overwrite or reset myIncrementor at any time. 

1. To get it out of global scope, convert your IIFE into a [Hilary Module](https://github.com/Acatar/hilaryjs/wiki/Registering-Modules).
2. To validate that your code works, 



1. To make the counterOperations immediately, and globally available, turn the function you just wrote into an iife (See _5. Immediately-invoked Function Expressions (IIFE)s_, in [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book)).
3. To get the properties off of the global (Window), convert your iife into a [Hilary Module](https://github.com/Acatar/hilaryjs/wiki/Registering-Modules).
4. Optionally, also convert it into a [require.js module](http://requirejs.org/docs/api.html#define).
5. Finally, convert the iife into an [ES6 Class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)