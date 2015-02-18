> **Note**, this wiki article is **under construction** and not yet complete. Please come back later

This article outlines the basics and most common use cases of the modelFactory.

### Defining a new `Model`

To define a new Model create an Angular service class and inject the `$modelFactory` dependency.

```javascript
var module = angular.module('services.people', ['modelFactory']);

module.factory('PersonModel', function($modelFactory){
  return $modelFactory('api/people');
});

return module;
```

This is the simplest form of defining a new modelFactory model that can be used to interact with an API exposed at `api/people`.

> **Note:** Contrary to most of the Angular style-guides it is suggested to define the name of the model in uppercase. We'll see later why.

Once the model is defined it can be injected into any arbitrary Angular component. You can either call the static methods directly on the model or instantiate it and invoke the instance methods.

```javascript
function SomeController(PersonModel) {
    // invoke a static method
    PersonModel.query();

    // create an instance
    var aPerson = new PersonModel({
        name: 'Juri'
    });
    
    // set additional properties
    aPerson.age = 29;
}
```

More on the available static and per-instance methods in the following sections.

### Model Lists/collections

- about the concept of model lists
- benefits

### Communicating with the REST api

#### Configuring model-factory

- defining an api prefix
- about stripTrailingSlashes
- ...

#### Fetching all available records

Executing `GET /api/v1/people` returns all of the available people. To call that endpoint using the model you can use the static method `query()` like

```javascript
function SomeController(PersonModel) {
    var vm = this;
    vm.people = [];
    ...
    PersonModel.query()
        .then(function(peopleFromServer){
            vm.people = peopleFromServer;
        });
}
```

`peopleFromServer` is a wrapped PersonModel collection.

**TODO:**
- passing filters

#### Fetching a record by id

Calling `GET /api/v1/people/123` returns an existing person identified by id 123. To call this endpoint use the `get(..)` function.

```javascript
//-> api/v1/people/123
PersonModel.get(id)
    .then(function(personFromServer){
        // personFromServer is a wrapped instance of PersonModel
    });

//-> api/v1/people/123?age=29
PersonModel.get(id, { age: 29 });
```

#### Creating a new record

```javascript
var aPerson = new PersonModel({
    name: 'Juri'
});

aPerson.$save();
```

`aPerson` will automatically be synched with the new values from the server. If you want more control, like displaying notifications on success/error, you can pass the optional callbacks:

```javascript
...
aPerson.$save(
    //success
    function(result){ /* do something meaningful */},
    //error
    function(response){ /* oops, something bad happened */ }
);
```

#### Updating an existing record

#### Deleting an existing record

