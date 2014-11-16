#### Create a basic app

```coffee
pipeline = require 'pipeline'

PipeCleaner = pipeline.createApp()
```

#### Enable debug mode on certain objects on the app

```coffee
PipeCleaner = require 'pipeline'

PipeCleaner = pipeline.createApp
  debug: 
    actions: ['actionKey']
    stores: ['storeKey']
    adaptors: ['adaptorKey']
  views: true
```

#### App Object

The App object now has some methods available: 

```coffee
PipeCleaner.createAction()
PipeCleaner.createStore()
PipeCleaner.createAdaptor()
```

and if you enabled views: 

```coffee
PipeCleaner.createView()
```

