This page contains an overview on which global prototypes are changed by SproutCore and how. 
At the same time the options are explored how these changes can be removed from the global prototypes.

### Function

#### Runtime fw

.property()

.cacheable()

.idempotent()

.enhance()

.observes()

#### core_foundation fw

.invokeLater()

### String

#### runtime fw, ext/string

.fmt

.w

#### core_foundation fw

.capitalize

.camelize

.decamelize

.dasherize

.escapeCssIdForSelector

.loc

.locWithDefault

.mult

#### core_foundation / system / string.js

.loc

.locMetric

.locLayout

##### IE only

.trim

.trimLeft

.trimRight

### Date

.now

### Number

.ordinal

### Array

#### ext/array

.replace

.unknownProperty

.indexOf

.lastIndexOf

#### Core Array

.isSCArray

.replace

.indexOf

.lastIndexOf

.objectAt

'[]'

.insertAt

.removeAt

.removeObject

.removeObjects

.slice

.pushObject

.pushObjects

.popObject

.shiftObject

.unshiftObject

.unshiftObjects

.isEqual

.compact

.without

.uniq

.flatten

.max

.min

.rangeObserverClass

.contains

.addRangeObserver

.updateRangeObserver

.removeRangeObserver

.addArrayObservers

.removeArrayObservers

._modifyObserverSet

.arrayContentWillChange

.arrayContentDidChange

._setupContentObservers

._tearDownContentObservers

.tearDownEnumerablePropertyChains

.setupEnumerablePropertyChains

.registerDependentKeyWithChain

._clonePropertyChainToItem

.removeDependentKeyWithChain

._resumeChainObservingForItemWithChainObserver

._addContentObserver

._removeContentObserver

._array_notifyRangeObservers

#### Enumerable mixin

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

#### Freezable mixin

.isFreezable

.isFrozen

.freeze

#### Copyable mixin

.isCopyable

.copy

.frozenCopy

#### Observable mixin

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
