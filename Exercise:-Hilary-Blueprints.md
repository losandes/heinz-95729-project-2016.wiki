Building on the [last exercise](https://github.com/losandes/Heinz95729/wiki/Exercise:-JavaScript-Modules), try implementing the [Hilary Blueprints](https://github.com/Acatar/hilaryjs/wiki/Blueprint), and leveraging them to validate arguments.

### Blueprint Module Validation
To get started,

1. Create a Blueprint that expects an `incrementCounter` property to be a function, and a `resetCounter` to also be a function. Register this blueprint as a Hilary Module, named `IMyIncrementor`.
2. Modify the Hilary Module that you created in the last exercise, adding `blueprint: 'IMyIncrementor'` to the definition.
3. To see if you got right, execute this test:

```JavaScript
Hilary.scope('myScope').register({
    name: 'IMyIncrementorFixture',
    dependencies: ['IMyIncrementor', 'myIncrementor'],
    factory: function (IMyIncrementor, myIncrementor) {
        'use strict';

        console.log('myIncrementor, when it is validated against IMyIncrementor, it should pass validation');

        var actual = IMyIncrementor.syncSignatureMatches(myIncrementor);

        console.log('expected', true);
        console.log('actual', actual.result);
        console.log('test passed?', actual.result);

        if (!actual.result) {
            console.log('errors', actual.errors);
        }
    }
});

Hilary.scope('myScope').resolve('IMyIncrementorFixture');
```