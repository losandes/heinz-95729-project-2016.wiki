> The examples used in this exercise are derived from Addy Osmani's [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book), available online for free.

> I find it's easiest to write the code for this exercise and then execute it in the Chrome console.

The following code has a pretty serious problem. The counter variable is a global, and can be effected by other code, so it's value cannot be trusted.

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

1. To protect this variable, encapsulate the example in a function. Make sure that the function returns the `counterOperations`.
2. To make the counterOperations immediately, and globally available, turn the function you just wrote into an iife (See _5. Immediately-invoked Function Expressions (IIFE)s_, in [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book)).
3. To get the properties off of the global (Window), convert your iife into a [Hilary Module](https://github.com/Acatar/hilaryjs/wiki/Registering-Modules).
4. Optionally, also convert it into a [require.js module](http://requirejs.org/docs/api.html#define).
5. Finally, convert the iife into an [ES6 Class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)