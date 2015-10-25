Building on the [last exercise](https://github.com/losandes/Heinz95729/wiki/Exercise:-JavaScript-Modules), try implementing the [Hilary Blueprints](https://github.com/Acatar/hilaryjs/wiki/Blueprint), and leveraging them to validate arguments.

### Blueprint Module Validation
In this exercise, we will create a Blueprint that can be used to validate the signature of a given module.

1. Create a [Blueprint](https://github.com/Acatar/hilaryjs/wiki/Blueprint) that expects an `incrementCounter` property to be a function, and a `resetCounter` to also be a function. Register this blueprint as a Hilary Module, named `IMyIncrementor`.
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

### Blueprint Argument Validation
In this exercise, we will create a Blueprint that can be used to validate the signature of an argument that is passed to a given function. Given the following module:

```JavaScript
Hilary.scope('myScope').register({
    name: 'Ctor',
    dependencies: ['hilary::Blueprint'],
    factory: function (Blueprint) {
        'use strict';

        var optionsBp,
            Ctor;

        Ctor = function (options) {
            var self = this;

            self.name = options.name;
            self.age = options.age;
            self.bio = options.bio;
        };

        return Ctor;
    }
});
```

Set `optionsBp` to this Blueprint, which requires a `name` property of type, string, a required `age` property of type, number, and an optional `bio` property of type, string.
```JavaScript
optionsBp = new Blueprint({
    name: 'string',
    age: 'number',
    bio: {
        type: 'string',
        required: false
    }
});
```

And add this validation check inside the `Ctor` function, before `self.name = options.name`. We call this _defensive coding_, or a _guard clause_. It's usually appropriate to throw an exception in these scenarios, but we're going to return the errors, so we can just log the output in this example.
```JavaScript
if (!optionsBp.syncSignatureMatches(options).result) {
    return optionsBp.syncSignatureMatches(options).errors;
}
```

Now run the test to see if you got it right:
```JavaScript
Hilary.scope('myScope').register({
    name: 'CtorFixture',
    dependencies: ['Ctor'],
    factory: function (Ctor) {
        'use strict';

        console.log('Ctor, when it is constructed, it should return an object that matches the options argument, if the options argument is valid.');
        var expected = {
                name: 'Trillian',
                age: 42,
                bio: 'Tricia Marie McMillan, also known as Trillian Astra, is a fictional character from Douglas Adams\' series The Hitchhiker\'s Guide to the Galaxy'
            },
            actual = new Ctor(expected);

        console.log('expected', expected);
        console.log('actual', actual);
        console.log('test passed?', (expected.name === actual.name && expected.age === actual.age && expected.bio === actual.bio));

        console.log('Ctor, when it is constructed, it should return an object that DOES NOT MATCH the options argument, if the options argument is NOT valid.');
        actual = new Ctor({
            name: 42,
            age: 'Trillian',
            bio: 42
        });
        console.log('actual', actual);
        console.log('test passed?', (expected.name !== actual.name && expected.age !== actual.age && expected.bio !== actual.bio));
    }
});

Hilary.scope('myScope').resolve('CtorFixture');
```
