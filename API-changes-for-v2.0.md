Switching to version 2.0 is going to give us the opportunity to fix things at the API level that aren't fixable in a point upgrade. This is an open (non-binding) list of API changes that folks would like to see.

SC.ButtonView - less configurable, more subclasses.

Nested Store behavior - nested store should interact with data source, and auto-promote successfully saved records to the parent store. (see [here](https://github.com/sproutcore/sproutcore/pull/1000).)