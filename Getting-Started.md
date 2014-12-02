## Installing

- `bower install model-factory --save`
- Include `bower_components/dist/model-factory-bundle.js` in your app
- Add `modelFactory` to your module
- Enjoy magic ;)


## Dependencies

- Angular >= 1.3
- deep-diff
- uri-templates

NOTE: You will need to include deep-diff and uri-templates references; you can use the bundled src if you want to include them all by default.

## Other Solutions

After doing quite a bit of research before writing this, I took a look at other solutions.  Here is what I found and why I wrote my own.

- [Restmod](https://github.com/platanus/angular-restmod)
Very nice solution but very opinionated and hyper-active. 22kb min

- [Modelizer](https://github.com/VasilioRuzanni/angular-modelizer)
Good but requires Lodash. 23kb min

- [ModelCore](https://github.com/klederson/ModelCore/)
Good but not very well tested and not active.

- [angular-watch-resource](https://github.com/marmorkuchen-net/angular-watch-resource) - Really only handles collections

- [angular-restful](http://esdrasedu.github.io/angular-restful/#/) - Very basic but nice

- [ngResource](https://docs.angularjs.org/api/ngResource/service/$resource)
Out of the box model layer, very limited.

- [angularjs-rails-resource](https://github.com/FineLinePrototyping/angularjs-rails-resource)
Too rails-ish.

- [angular-nested-resource](https://github.com/roypeled/angular-nested-resource) - Okay API, not loving the nested architecture.

- [Aar.js](http://aarjs.com/)
Very light, not sure what value this adds.

- [Angular Activerecord](https://github.com/bfanger/angular-activerecord)
A copy of BackboneModel but doesn't really work with Angular patterns.

- [Angular-Data](http://angular-data.pseudobry.com/)
Not really a model layer but a data store.  Very very heavy ( 67kb min )

- [ngActiveResource](https://github.com/FacultyCreative/ngActiveResource)
Very ruby-ish api.  Requires lodash.  Has validation but thats not needed in angular if you do it right.

- [restangular](https://github.com/mgonto/restangular) 
I don't consider this a model layer; it feels moore like a fancy http layer that returns promises because everyone complains about ngResource not doing it.  It requires underscore.

- [BreezeJS](http://www.breezejs.com/) 
This is a very full featured model/cache/validation etc.  Its framework agnostic, which means it follows its own patterns and not angulars.  Its very heavy, requires server data massaging, and the API looks like Microsoft Entity Framework.

- [ng-backbone](https://github.com/adrianlee44/ng-backbone)
Another backbone model clone.  This one actually requires backbone and lodash.