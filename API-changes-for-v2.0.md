Switching to version 2.0 is going to give us the opportunity to fix things at the API level that aren't fixable in a point upgrade. This is an open (non-binding) list of API changes that folks would like to see.

SC.Object.create
The big lesson-learned from the ember transition was that allowing extend-in-create is a major source of slowdown in the framework. The key is to avoid all of the code required to add properties and bindings in .create(), instead only allowing the setting of raw properties and methods. What we currently have as "create" needs to turn into "extend then create". We may want to add a convenience method such as "createSingleton" to allow extend-and-create in one move (ember has 'createWithMixins').

SC."instances"
SproutCore has four (at least) objects that spin up on Ready and are used globally: device, browser, platform, and worst of all RootResponder. If these were moved to the SC.Application instance, we could remove a lot of global accessing, which is generally considered to be a good thing.

SC.ObjectController
- Remove ability to set content an array and have it pretend it's the first object. This magic behavior adds complexity and cognitive overhead in order to save a few keystrokes.

SC.ButtonView
- less configurable, more subclasses.
- Remove support for controlSize, which is a hack to support Ace's terrible fixed-button-height theme resources. OR automate the setting of the height somehow.

States - consider removing ASYNC. It's a complicated API, which can mostly be replaced by an intermediate state. It does pause all routing and events, which solves a state machine theory problem, but only falsely: since we're in a browser, we can't actually pause (e.g.) routing via URL while in ASYNC.

SC.Drag - Maybe just kill it and start from scratch. Definitely support something simpler as well.

SC.Binding - Change up binding transforms to be more explicit about directionality (see issue #851 and related discussion). Possibly via two methods: transformFrom and transformTo?

SC.Timer - It's been suggested that this class's API is a bit odd. Now's the time to fix it.

### datastore framework
Nested Store behavior - nested store should interact with data source, and auto-promote successfully saved records to the parent store. (see [here](https://github.com/sproutcore/sproutcore/pull/1000).)

Store - retrieveRecords calls for the same record type should be queued up and submitted at the end of the run loop. Some of its default automatic behavior (e.g. sending a query to the data source the first time you find() for a given record type) should be toned down or removed.

SC.Record - Reconsider the odd thing where destroy is overridden to mean "delete the record".