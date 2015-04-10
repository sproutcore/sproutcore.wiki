This page contains an overview on which global prototypes are changed by SproutCore and how. 
At the same time the options are explored how these changes can be removed from the global prototypes.

# Function

.property()

.cacheable()

.idempotent()

.enhance()

.observes()

# String

.loc

# Array

## Enumerable mixin
.nextObject
.enumerator
.firstObject
.lastObject
.sortProperty
.mapProperty
.filterProperty
.groupBy
.find
.findProperty
.everyProperty
.someProperty
.invoke
.invokeWhile
.toArray
.getEach
.setEach

## Freezable mixin
.isFreezable
.isFrozen
.freeze


## Observable mixin
.isObservable
.automaticallyNotifiesObserversFor
.get
.set
.unknownProperty
.beginPropertyChanges
.endPropertyChanges
.propertyWillChange
.propertyDidChange
.registerDependentKey
.registerDependentKeyWithChain
.removeDependentKeyWithChain
._chainsFor
._kvo_addCachedDependents
._kvo_computeCachedDependentsFor
._kvo_for
.addObserver
.removeObserver
.hasObserverFor
.initObservable
.destroyObservable
.addObservesHandler
.removeObservesHandler
._configureObserversHandler
.observersForKey
._notifyPropertyObservers
.bind
.didChangeFor
.setIfChanged
.getPath
.setPath
.setPathIfChanged
.getEach
.incrementProperty
.decrementProperty
.toggleProperty
.notifyPropertyChange
.allPropertiesDidChange
.addProbe
.removeProbe
.logProperty
