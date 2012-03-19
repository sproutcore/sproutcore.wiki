## Directory structure

This is merely my thoughts on a possible restructuring of SproutCore's many frameworks into a few big ones that make it easier to decide *where* new files go.

```
sproutcore
 `- frameworks
 |  `- runtime
 |  `- metal
 |  `- views        # Core SproutCore views
 |  |  `- core      # core view stuff goes here
 |  |  `- label
 |  |  `- image
 |  |  `- container
 |  |  `- scroll    # I think this is important enough to live here
 |  `- controls     # Common controls used in applications
 |  |  `- button
 |  |  `- select
 |  |  `- checkbox
 |  |  `- radio
 |  |  `- text field
 |  |  `- split
 |  `- datastore
 |  `- widgets      # A directory of SC's widgets
 |  |  `- toolbar
 |  |  `- tab
 |  |  `- list
 |  |  `- grid
 |  |  `- table
 |  |  `- progress
 |  |  `- audio
 |  |  `- video
 |  `- statechart
 |  `- templates    # SC port of Ember.js
 |  `- touch        # Rework of touch stuff using Majd Taby's sproutcore-touch as a basis
 `- apps            # I think this should be moved to a separate repo.
 `- themes
```

@publickeating mentioned that `controls` and `widgets` seem arbitrary, and that it might make more sense for them to be merged into one framework.