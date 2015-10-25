Building on the [last exercise](https://github.com/losandes/Heinz95729/wiki/Exercise:-JavaScript-Functions), try implementing the module pattern in several different ways:

### IIFE
> Also See _5. Immediately-invoked Function Expressions (IIFE)s_, in [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book)

By converting the function into an IIFE, it will become immediately, and globally available. The IIFE is a pattern that takes advantage of stable, native JavaScript - no third-party libraries required.

1. Wrap the function in round brackets `()`, and add another pair of round brackets immediately after the closing curly bracket, inside the other round brackets (i.e. `(function () {}())`). Set the output of this IIFE to a variable called `myIncrementor`.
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
2. Make sure to name your scope, `myScope`
2. To validate that your code works, execute the following test:

```JavaScript
Hilary.scope('myScope').register({
    name: 'myIncrementorFixture',
    dependencies: ['myIncrementor'],
    factory: function (myIncrementor) {
        'use strict';
        
        var reps = 5, i, lastRep;

        myIncrementor.resetCounter();

        for (i = 0; i < reps; i += 1) {
            lastRep = myIncrementor.incrementCounter();
        }

        console.log('myIncrementor, when it is reset and incrementCounter is called a given number of times, it should increment the count the number of times requested');
        console.log('expected', reps);
        console.log('actual', lastRep);
        console.log('test passed?', reps === lastRep);        
    }
});

Hilary.scope('myScope').resolve('myIncrementorFixture');
```

### Not Satisfied Yet?
Read up on [ES6 Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes), and see if you can get this all to work, using ES6 features.