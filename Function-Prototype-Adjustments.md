### Function

#### Adjustments

##### Runtime fw

.property()

.cacheable()

.idempotent()

.enhance()

.observes()

##### core_foundation fw

.invokeLater()


#### Syntax proposal

##### SC.property()

In order to remove the .property() and .property().cacheable() functions from the Function prototype we could replace this with a required call.

Original:
``` 
  myProp: function (key, val) {

  }.property('otherProp').cacheable()
```

Please add any proposal below:

Proposal (ML): I think the following shouldn't be too much of an inconvenience:

```
  myProp: SC.property(function (key, val) {
   
  }, 'otherProp').cacheable()
```
