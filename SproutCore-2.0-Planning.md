# Introduction

This is the planning document for SproutCore 2.0, the next major version release of SproutCore.  This is *not* a final plan and at any time will contain several ideas that may or may not be a part of SproutCore in the future.  In essence, this page is meant to gather ideas and stimulate further discussions elsewhere.  So take what you read here with a grain of salt, it's a work-in-progress and doesn't represent the official opinions of the SproutCore project.

# What is SproutCore 2.0?

The following is just some talking points about SproutCore and version 2.0 without getting into too much detail.

SproutCore 2.0 is:

* A chance to speed-up the _evolution_ of SproutCore by removing the backwards compatibility requirement.
Since SproutCore 1.6, each new version has strived for 100% backwards compatibility with the previous version as per the versioning rules that state that a minor '1.x' release can introduce new API but not break API.  However, this puts a strain on each iteration, because some of the old API was not planned well enough and to properly deprecate it and phase it out is slow.  With a major release, we can speed up the evolution by revisiting a lot of API without having to be _as_ concerned about breaking changes.
* A leap forward _along_ the SproutCore 1.x path.
SproutCore 2.0 will play to and expand on the current SproutCore's strengths.  SproutCore is exceptionally good at building complex software for the web.  Part of what makes it so good are: the core runtime technologies, the statechart framework, the data store, the UI library (in particular the containing type views), the build tools, etc.  SproutCore 2.0 should strive to make all of these parts better and easier to use.  SproutCore 2.0 should also strive to address the remaining pain points in web software development.
* A reasonable migration from SproutCore 1.x.
Moving a SproutCore 1.x app to SproutCore 2.0 should be reasonably achievable.
* The framework for creating the fastest software for the web.
SproutCore is already exceptionally fast, in particular, version 1.10 could be the fastest version yet.  However, fast means a lot of things:  fast to launch, fast to load, fast to "run", fast to display a dialogue, fast to scroll through a list, etc.  In terms of fast to launch, SproutCore is already about as fast as possible.  A very small `index.html` file with a simple loading message is served at the root of all SproutCore apps, which means the actual initial launch is lightning fast.  This is *not* the load speed.  At some point after the initial launch, the actual code finishes loading and then the application starts running.    SproutCore 2.0 should strive to improve the launch speed if possible.  However, launch speed is a very small fraction of the app experience, probably less than 1%.  Fast to run, is more important and if you're doing things right, SproutCore is again already about as fast as possible for a lot of things.  SproutCore 2.0's job is then to 1) make it easier and clearer to do things right, 2) make it harder to do things wrong, 3) improve the internal performance wherever possible.
* The best and most complete _software development platform_ for the web.
SproutCore 2.0 should still be thought of as a platform: a runtime environment, an application framework, a UI library and build tools.  You will not be mixing SproutCore into apps based on other frameworks or libraries.  And while you could still mix other libraries into SproutCore yourself, SproutCore should strive to provide everything you need or bridges to the "accepted" libraries for doing things (think jQuery, Raphaël.js, possibly Modernizr).
* The platform providing the fastest way to develop software for the web.
This is essentially a repeat of the previous bullet, except placing an emphasis on how the tools and components can be used to speed up development.  Web app development is still largely a bare metal type of task.  Where SproutCore shines is in doing things like generating image sprites that "just work" on retina displays, on slicing images through code, on making view adjustments and animations dead simple, on getting complex controls in your app for "cheap", etc.  SproutCore 2.0 should keep adding to the toolset in order to remove as many of the tedious web app development tasks as possible.
* A re-working of the SproutCore 1.x UI framework for small, medium, large and extra large screens and retina displays.
Every view and control in SproutCore 2.0 should be usable regardless of the screen size or pixel density.
* An expansion of the SproutCore 1.x UI framework with several new easy-to-use views and controls.
Several new views and controls should be added in SproutCore 2.0.
* A framework with a patterned, memorizable and excessively documented API.
The 2.0 API should remove all overloaded arguments and non-SproutCore patterns.  This is to make the API more memorizable and discoverable.  A new developer should be able to guess at what methods will be supported in code they haven't used yet, simply based on the code they have seen.  An experienced developer should not have to revisit methods, because they couldn't remember what the arguments are because they can be overloaded.

SproutCore 2.0 is not:

* A radical departure from SproutCore 1.x.
* A dumbing down exercise.  
It's easy to look at something large and complex and say "it's too big, nobody needs all this, let's trim it down to the fundamentals".  This goes for frameworks and business organizations alike, but so-called "re-orgs" are often huge wastes of time and effort.  While a re-org can be useful when the current structure doesn't work, it's no guarantee that the new structure will work any better.  And when something is pared down to the base, it just means that every user is required to build their own "house" on top of it, with vastly varying results.  Architectural code is exceptionally hard to write and when deadlines are looming, it's almost always going to be wrong.  Worse, each custom implementation is wildly different, making it hard to learn the code and to maintain a real application when the original developers move off of the project.  We believe that a surprisingly high amount of the necessary architectural code is identical between all apps and so each developer should not be "re-inventing the wheel" each time.  SproutCore already works and it works amazingly well when you are able to learn it all.  Therefore, while SproutCore is large, we believe that in order to do big things, you need a big platform.  Or at least, to do big things quickly, repeatably, without breaking the bank on developers and achieving an excellent result, you need SproutCore.
* A drop-in library for a website.

# Goals
