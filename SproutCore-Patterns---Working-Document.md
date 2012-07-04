# SproutCore Patterns

The following working document is meant to capture the best-in-class practices that SproutCore developers should follow when writing applications.  Some of these practices will be related to general practices of writing good code or of writing good JavaScript, but hopefully most of the practices are easy-to-follow guidelines to working with the framework that can be shared with new SproutCore developers.

## Avoid using the 'layerId' property on SC.View subclasses.

Reasoning:  SproutCore auto-generates element ids, which are used for proper event handling and DOM updating.  Because element ids must be unique, a seemingly innocuous layerId may result in very strange behaviour.  For example, I recently saw a problem where two childViews had the same layerId, but only one was supposed to be visible at a time.  Obviously, this didn't work because they were still both present in the DOM and only the first one matched would ever update.  A theoretically more sinuous problem would be having layerId defined on a View that is later extended, resulting in each instance of the View having the same element id 