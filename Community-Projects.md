# Community Project Ideas
We are organizing an effort to come up with an idea for a community project to serve as an example of a SproutCore application following best practices, and to also serve a purpose for the community. Most of the ideas so far have focused on bringing a learning tool to the community for new developers.

The ideas that have been presented so far have been discussed through the sproutcore-dev mailing list, and are described in more detail below. 

## Interactive Tutorial
**Presented by [ktornwall](https://github.com/ktornwall)**

The interactive tutorial is based on already existing projects made by other frameworks that provides a learning tool for their framework that is right in the browser. The benefits of creating a tool like this means that you can introduce your framework to new users without requiring them to install anything, and it provides an interactive way to teach best practices of the framework to new users in an engaging format.

Examples of these kinds of interactive tutorials can be found for frameworks such as

* [Knockout](http://learn.knockoutjs.com/#/?tutorial=intro)
* [Go](http://tour.golang.org/#1)

The tutorial app could even serve as an example SproutCore application, mainly for more experienced users who want an example of a larger system than what would presented in a tutorial. I know it can be very rough jumping into SproutCore for the first time and I think something more interactive may help make that process easier.

## SproutCore App Store
**Presented by [topherfangio](https://github.com/topherfangio)**

When I originally proposed this idea, it was my intention to build something fairly small, but still useful, as an introductory, open-source SproutCore application that people could download and play with and see a set of best-practices for different situations. To that end, I really think we should start small and build out more cool features as we go.

The project that came to my mind was a simple place where SproutCore developers could upload (or maybe link to) their SproutCore-related project and we could post comments and/or give feedback, ratings and reviews. Now that I say this, I guess I kind of envisioned an "App Store" of sorts, although I currently have no intention of allowing people to charge for the projects they upload (granted, if SproutCore becomes more mainstream, I would totally be open to this idea).

I believe this kind of app could really show off some of the strengths of SproutCore, especially things like using a SparseArray to load large lists of data with smooth scrolling; how to setup models and relationships; how to properly use SC.Query to search for results or perhaps even how to search on the server if the need arises.

I think we could start this out very basic with just the ability to upload a project with a name, description, link and some screenshots (and obviously the ability to browse these) and then begin adding features like the comments/reviews, categorization with pretty grid views like Apple's app store, and perhaps eventually the ability to download and/or charge for said project.

## Social Learning Application
**Presented by [mauritslamers](https://github.com/mauritslamers)**

I want to propose to build a learning tool. I have put forward this idea already earlier on IRC, and Katherine also mentioned a similar idea. I think though that my proposal is a bit bigger than just an interactive learning tool. For this pitch I use LearningSC as code name.

LearningSC is a multi-user application in which people can learn about SproutCore. It works as a domain specific social network, which means that every user in the system should be able to be both a student following lessons as well as being a teacher grading work of other students, creating lessons and lesson materials. One way of becoming a teacher could be that when a student passes a certain exercise, he or she can get grading rights on that exercise.
Every student should be able to create new lesson material, but whether it ends up in the "global" system depends on feedback from others (especially teachers).

LearningSC could show off SproutCores strong points by having its lessons being modules/bundles which can be selected and loaded automatically. If a route is given, LearningSC should be capable of automatically loading the right module, and enter the right substate of the lesson. This can show off the state charts beautifully, especially in combination with localStorage/SC.UserPreferences. This can also be used to show how to deal with permission levels inside an application. Automatic validation and/or the documentation on how to use the validators, or how to use validation in combination with a state chart seems to be currently not very well maintained, so this could be a nice way of fixing this.

The design of LearningSC should be as generic as possible. SproutCore consists of elements from many different (programming) paradigms, and it should be possible to approach these elements from different angles. Moreover, having a generic system allows for more kinds of exercises than just SproutCore, which can help make us reach more people and interest them in using SproutCore in other ways than would be possible if it were purely a SproutCore-focused design.

LearningSC could have quite a few interesting side effects, one of them being (the already mentioned) making people interested in SproutCore and attracting new community members. Another effect could be that the project can be used to find new members for the core team(s): if someone has a sufficient level of understanding, he or she can become a committer, or reviewer etc.

Taking LearningSC offline would also be a very nice and interesting feature, because of all web frameworks I think SproutCore is the most suited for offline applications, or applications which can run on unreliable connections. I am currently wrapping an SC app using Cordova. This kind of approach enables creating (mobile) apps which would enable people not having stable internet connections to download modules and do training also when there is no internet connection.

The technical dependencies of the project could be github as main server platform, (pull requests for the learning environment, with feedback, automatic testing of modules for compatibility etc), but there should also be a database system for tracking user progress. Because of my current experiences with having online and offline apps using CouchDB (and its client side counter part PouchDB) I propose to use those as the main database system.

I am very well aware of the number of ideas here and that this entire system is quite big. I think however that this system can be built using a longer-term approach, where we could start by creating a very simple shell around modules with interactive versions of (parts of) existing tutorials and slowly build our way up. By keeping LearningSC open to other types of content, it will become easier for other people to jump in and help out.

To finish my pitch with (I expect) the least popular proposal: I would suggest to put this project under a non-MIT license, preferably something GPL-like. I like the MIT license very much, most of the things I create are under the MIT license. For this project however I think that only with help from outside it is only possible to build the entirety of the project. I think a license which requires people to contribute will help achieving that.
Secondly, I think that for the benefit of the community we should try to control how others might use our project. I would not like to see some company taking the idea and the source, building a huge online learning environment from it and then charging everyone a fortune to use it, without having to contribute massively to the community.

## Community Project Organizer
**Presented by [mauritslamers](https://github.com/mauritslamers) and [dcporter](https://github.com/dcporter)**

While discussing community workflow it occurred to us that we could upgrade one of our example todo apps to create a full-featured project organizer such as [Trello](http://trello.com), which we could use to track efforts being done in the community projects. 

# Discussion About the Presented Ideas

During the [IRC meeting on 10/30/2013](http://sproutcore.weidestraat.nl/meetbot/sproutcore/2013/sproutcore.2013-10-30-15.02.html) we discussed some of the benefits and drawbacks of the ideas presented over the previous week via email. It was determined that everyone was in agreement that an app that presents some sort of learning/teaching platform is what we want, as each of the ideas presented was modular training plus an additional component (interactivity, app store component, social component).

The scope of each idea was raised as a concern, and it was determined that would get a minimum viable product out of each idea with a reasonable amount of effort. Though, the overall scope and needed effort is still enough of an issue that we are not looking to immediately start this project as most of the people who may contribute to such an effort are often quite busy and it would impact progress greatly.

The impact of community size was also discussed in reference to the projects that would require user activity to drive the success of the project. There aren't thousands and thousands of people actively contributing or discussing SproutCore, which may indicate that an app driven by user-created content may not be extremely successful. As geojeff put it during the meeting, "if you build it, will they come?".

As we don't seem to have the capacity to manage a project of this size currently, we have tabled the discussion for a later date.