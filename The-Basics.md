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

### What you'll get out of the box

First of all, there's a set of build-in functions that cover most basic use cases.

Static methods are:

- `PersonModel.query()` - executes a `/api/people` call and expects an array of Person as the result.
- `PersonModel.get(123)` - executes a `/api/people/123` call and expects a single instance of a Person.

Per-instance methods are:

- `somePerson.$save()` - executes a `POST /api/people` or `PUT /api/people/{id}` depending on whether we have a new or an existing model (id property is > 0). The body contains the JSON serialized data.
- `somePerson.$destroy()` - executes a `DELETE /api/people/{id}` having no data in the body. The intent is obviously to permanently delete a person.

### Model Lists/collections

- about the concept of model lists
- benefits

### Communicating with the REST api

#### Configuring model-factory

- defining an api prefix
- about stripTrailingSlashes
- ...

#### Fetching all available records

**HTTP call:** `GET /api/v1/people`

Use the static method `query()` like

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

**HTTP call:** `GET /api/v1/people`

Use the static method `get(...)`.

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

**HTTP call:** `POST /api/v1/people` (containing the JSON record as payload)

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

**HTTP call:** `PUT /api/v1/people/<id>` (containing the JSON record as payload)

Updating an existing record has the same API as creating a new record. Simply call `$save()`. Internally, model-factory verifies whether the `id` property has some value greater than zero and in that case will execute a `PUT` statement rather than a `POST`.

```javascript
var aPerson = new Person({
   id: 123,
   name: 'Juri'
});
aPerson.$save();
```

#### Deleting an existing record

**HTTP call:** `DELETE /api/v1/people/<id>`
