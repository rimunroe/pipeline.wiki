```coffee
App.createAdapter(name, options)
```

```coffee
App.createAdapter('crackersAdapter', 
 
  syncCrackerPrice: -> 
    $.ajax
      type: 'PUT'
      url: 'api/0/crackers/price/'
      data: @stores.crackers.getPrice()
      success: @actions.crackers.priceSynced
      error: (xhr, error) -> 
        @actions.crackers.priceSyncError(error)


  stores: 
    'crackers': -> 
       if @stores.crackers.needsSync() then @syncCrackerPrice()


