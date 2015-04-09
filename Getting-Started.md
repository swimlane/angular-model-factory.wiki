## Installing

With bower: 

```
$ bower install angular-model-factory --save
```

or you can download from the GitHub repo and manually include the proper files from the `dist` folder.

Bower will install `angular-model-factory` and the dependencies; `deep-diff` and `uri-templates`. Include these in your application either manually like:

```html
<script data-main="main" src="bower_components/deep-diff/index.js"></script>
<script data-main="main" src="bower_components/uri-templates/uri-templates.js"></script>
<script data-main="main" src="bower_components/model-factory/dist/angular-model-factory.js"></script>
```

or with RequireJS like:

```javascript
require.config({
  paths: {
    angular: 'bower_components/angular/angular',
    'deep-diff': 'bower_components/deep-diff/index',
    'uri-templates': 'bower_components/uri-templates/uri-templates',
    'angular-model-factory': 'bower_components/model-factory/dist/angular-model-factory'
  },
  shim: {
    angular: {
      exports: 'angular'
    },
    'deep-diff': {
      exports: 'DeepDiff'
    },
    'angular-model-factory': [
      'angular',
      'uri-templates',
      'deep-diff'
    ]
  }
});
```

Add `modelFactory` as dependency to your angular module like:

```javascript
var app = angular.module('myapp', ['modelFactory'])
```

Enjoy magic ;)


## Dependencies

- Angular >= 1.3
- deep-diff
- uri-templates