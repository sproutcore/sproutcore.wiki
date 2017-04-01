# Introducing SproutCore
(Note: as you can see this is mainly a layout, but contains some valid points. The part of the Buildtools being written in Ruby is deprecated, as the project has switched to the NodeJS based BT).

i.e. what is a cloud application
 
* Modern web browsers can be used to build fully-functional applications that have the same richness, responsiveness, and even offline capabilities as native desktop or phone apps.
  * We call these types of applications "cloud applications" because they run business logic in the browser, but store their data in the cloud.
  * What is a cloud app - how does it differ from web and desktop apps 
* SproutCore is a modern HTML5 application platform for building rich cloud applications without plugins 
  * It includes a JavaScript framework that provides many common application functions such as data management, server interaction, property bindings, event handling and views.
  * It also include a set of build tools that will combine your source files to produce a bundle of HTML, CSS, and JavaScript optimized for deployment on the web.
  * SproutCore is more than just some code, it's an entire way of thinking about how you build an application for the cloud.  
    * Cloud development is unlike traditional web or desktop development.
    * By following the methodology described by SproutCore, you can spend a lot less time just trying to make your app work and more time building cool features. 
* SproutCore is open source.  
  * SproutCore was developed at Sproutit for its line of web-based small business apps.
  * It was open sourced so that anyone who wants to build cloud applications can avoid reinventing the wheel.
auto transport rates

- Since then, over 50 developers have contributed code to SproutCore.  It has been used in dozens of commercial applications including some high-profile consumer apps.
- You can use SproutCore freely in your own apps and contribute your own features and bug fixes as well.

What comes in the box?
* SproutCore includes a JavaScript framework made up of several smaller frameworks.   It also comes with build tools
* Framework
  * Runtime - provides property observing, bindings, runloops, basic object management
  * Datastore - define your data model with a full ORM.  Includes technology to help you sync your data with the server and to stage and propagate model changes throughout your app.
  * Foundation - provides basic web-browser specific application level functions including event handling, the view layer, routes
  * Desktop - mostly UI features specific to desktop-style applications.  Designed to run in IE, Firefox, Safari, Chrome, Opera
  * Mobile - UI features specific to mobile-style applications.  Designed to run in MobileSafari and other webkit-based browsers
* Build tools
  * Adds many of the features common to native-style build systems to JavaScript. Including:
    - Shared libraries and dependency management (ensuring libraries load in the right order and link correctly)
    - Code and resource optimization
    - A flexible Buildfile allows you to customize the build process to your liking, even adding extra build steps if needed.
  * Unlike most build systems, the SproutCore build tools are designed to auto-detect the structure of your app and build it properly.  You will never need to create a file that lists all of the files you want to build or anything like that.
  * Build tools are written in Ruby, but you run them from the command line.  
    * You do not need to know any Ruby to use the build tools.
    * When you deploy your application, it will contain only HTML, CSS, and JavaScript.  You do not need Ruby on your servers.  Only Apache (or any other static web server) is needed.
    * If you do happen to know Ruby, you can access all of the build tools as a Ruby library.  This is an advanced technique that most people will never need to use.

# Building a SproutCore Application: A Quick Tour

1. Create an app using sc-init
  * Built-in generators from the build tools automatically setup your project, add unit tests and help enforce good coding guidelines.
2. Define your model
  * Design your schema based on the types of records you might need to exchange with the server.
  * Use sc-gen to add new model records
  * Define the property types and relationships on your records.  
  * Define fixtures to give you some sample data to work with
3. Trying it for the first time
  * During development, you can set your app by running sc-server.  
  * sc-server is a simple web server that will dynamically compile your app as needed.  This way you can change some files and hit refresh in your browser to see your app running immediately.  Even though you never explicitly compiled your app, it will actually run in the browser just like it will when you go to production.
  * sc-server can also proxy certain URLs to another backend server. Often you will develop by visiting sc-server to load your app and then have sc-server proxy to a development server for your backend so you can test with real data.
  * You can start to play with your model by starting sc-server and then visiting http://localhost:4020/your_app
  * Open the JavaScript console and try creating records, manipulating them, etc.
  * We suggest using Safari/Webkit and the WebKit Inspector.  SC has special features designed for these dev tools.
4. Design your views
  * Views are configured in a Page object.  A default main_page.js is added to your english.lproj folder.  You can add other .lproj folders for localization later in the process.
  * When you design views, you can set properties and layout.
  * Eventually we will have a drag-and-drop UI designer that will generate a page object for you.
5. Add custom views
  * If you need to create views with custom logic in them; or maybe add a new type of control, you can add a custom view.
  * Use sc-gen to add the view.  
  * Also adds unit tests.  You should write unit tests for your views to make sure they can work independently of your application.  This makes them reusable for future work.
  * You can name custom views in your page design just like any other view.  This will work in the drag-and-drop UI designer as well.
6. Add controllers and bindings
  * A controller acts as an anchor to your application.  
    * You set its "content" property to point to a model object or to another controller and then you use "bindings" to connect properties on the controller to properties on your views. 
    * The controller will then relay changes in your model to your views.
    * Your views will change their own properties in response to user actions.  The controllers will relay those property changes to your model, and so on.
  * You add controllers to your app using sc-gen.  Then add bindings to your view design and to the controller objects themselves
  * At this point you will be able to see your fixture data in your UI, make changes to it, and watch all of your business logic work.
7. Add Responders
  * Controllers will relay data changes, but another part of your app involves handling high-level state changes.  For example, your UI may display certain views when the user's data is still loading; other views when the user has no data and needs to add some; and yet other views when there is data visible and ready to edit.
  * You can implement this part of your app "free-hand" by simply writing code on controllers or on objects you create yourself.  Or you can use the SproutCore Responder system.
  * Responder objects respond to "Actions" sent by your user interface and then reconfigure your application.  You can model them by designing "statecharts". (The default model now is to use the StateChart framework)
  * Responders are a newer part of the framework that have the potential to eliminate one of the last remaining sources of "spaghetti" code in your applicaton, but many developers still just freestyle this part of the app in a way that makes sense to them.
8. Add a DataSource
  * Now that your app is basically functioning, you can hook your app to  the server. 
  * You can use any server backend you like.  The technology does not matter.  
  * You write a DataSource class that interfaces with your server and your Model objects.  SproutCore will automatically call your data source whenever it needs to fetch data from the server or commit changes back to the server.  You can also push data from the server at any time.
  * You add a data source and implement the callback methods to talk to your server.  
    * If a JS library already exists that can talk to your server, you could write your data source as a wrapper around that library
    * If you need to write this from scratch, SC.Request provides an easy way to do Ajax without needing to use another library like jQuery or Prototype
  * Data source is another great place to add unit tests.
9. Adding localizations
  * If you plan to launch with multiple languages, you can add a new language using sc-gen.
  * Your app has a default language (usually english) and one or more target languages.  When building for a target language, the build tools will use all the files in your default language .lproj directory.  Any files with the same name in the target language .lproj will be used instead.
  * All new projects come with a strings.js file.  This is where you put strings you want localized.  Usually you will add one strings.js file per .lproj directory.
  * In your code, you can localize any string by calling the .loc() method on it.  This will lookup the string in the localizated strings.js file and use it if available.
  * Once you build your lproj directories, you can usually send your strings.js file off to someone to have it localized.
  * You can also add a localization for each of your view designs, allowing you to override specific settings (especially the layout) for each view.
10. Testing
  * You now have all of the pieces of your app in place.  
  * You will probably want to test it on lots of different browsers. 
    * This is where unit tests come in.  
    * SproutCore's unit test runner makes it easy to run your unit tests on different browsers.
    * You can actually write unit tests that will launch you app, perform actions, and verify the results.  This is a great way to make sure your app will run properly all the time.
    * Bigger projects may integrate the tests with Selenium to automate this testing process.
11. Deploying
  * When you are ready to deploy your app, all you need to do is run sc-build.  
  * sc-build generates a bundle of HTML, JS, and CSS inside a directory with a MD5 hash code as a build number.
    * The hash code is based on the contents of the files, so changing your files will change the hash code.
  * When you deploy your app, you just need to copy the entire contents of the tmp/build directory to a static web server.  
  * Your web server should be configured to serve everything EXCEPT for the index.html file with a 1-year expiration header.  This will allow your assets to be cached "permanently" on browsers once they load them.
Since the index.html file references the resources it needs by build number, deploying a new version of your app will automatically load the new assets.
  * Once you've copied your files out, you should symlink the build directory for the app you want to load to the actual URL you want the user to visit to load your app.  
    * Example:  if you want ppl to visit your app at http://myapp.com/appname and your built project has a directory called static/appname/123efab45aeb29c3de4, then you should symlink /appname -> /static/appname/123efab45aeb29c3de4.
    * You can actually have multiple built versions of your app deployed this way since each one will have a different build number.  Just create a different symlink to each version you want to load.
12. Congrats!  You've built and deployed a commercial-grade cloud application using SproutCore

