Switching to version 2.0 is going to give us the opportunity to fix things at the API level that aren't fixable in a point upgrade. This is an open (non-binding) list of API changes that folks would like to see.

SC.ButtonView
- less configurable, more subclasses.
- Remove support for controlSize, which is a hack to support Ace's terrible fixed-button-height theme resources. OR automate the setting of the height somehow.

Nested Store behavior - nested store should interact with data source, and auto-promote successfully saved records to the parent store. (see [here](https://github.com/sproutcore/sproutcore/pull/1000).)

Store - retrieveRecords calls for the same record type should be queued up and submitted at the end of the run loop. Some of its default automatic behavior (e.g. sending a query to the data source the first time you find() for a given record type) should be toned down or removed.

States - consider removing ASYNC. It's a complicated API, which can mostly be replaced by an intermediate state. It does pause all routing and events, which solves a state machine theory problem, but only falsely: since we're in a browser, we can't actually pause (e.g.) routing via URL while in ASYNC.