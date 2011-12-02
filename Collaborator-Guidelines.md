# Collaborator Guidelines
## Introduction
The following guidelines describe how SproutCore is maintained and improved through the combined efforts of a community of collaborators working together to create the best and most fully featured client-side JavaScript development framework.  

If you are interested in contributing to the growth and development of SproutCore in even a small way, please take a moment to familiarize yourself with this guide.  You will find that there are different roles available, such that one should suit your desired involvement.

This is a living document and will be constantly re-evaluated and updated as it is put to use.  If you know of any way that we can improve our processes, please use [sproutcore-dev@googlegroups.com](mailto:sproutcore-dev@googlegroups.com) for suggestions.

## What is SproutCore?
From a developmental viewpoint, SproutCore is not just a single JavaScript framework, but a collection of projects, the most notable being: [sproutcore/sproutcore](https://github.com/sproutcore/sproutcore), the aforementioned JavaScript framework; [sproutcore/abbot](https://github.com/sproutcore/abbot), the build tools and development server and [sproutcore/sproutguides](https://github.com/sproutcore/sproutguides), the user guides.  

There are also several other smaller projects that make up the SproutCore ecosystem, such as the TextMate bundle, [sproutcore/sproutcore-tmbundle](https://github.com/sproutcore/sproutcore-tmbundle) and therefore, there are many projects that could use your expert skills and if you wish to create a new project for the benefit of the community, there is also a process for that described below.

## Developer Roles
To serve both the interests of engaging a vibrant community of developers and of maintaining the highest quality product, we will follow a tiered contribution structure for developers.  This structure is based heavily on the [WebKit policies](http://www.webkit.org/coding/commit-review-policy.html), which have been successful for the WebKit Open Source project.

### Contributors
Any person may contribute to SproutCore by submitting pull requests on github.  The guidelines for getting a pull request accepted are here: [Code Contribution Guidelines](https://github.com/sproutcore/sproutcore/wiki/Code-Contribution-Guidelines).  Once the Contributor has submitted the request, a Reviewer will review it.  If the request is not accepted, the Reviewer will try their best to explain the reasoning and will offer some guidance as to what would make the request acceptable.

### Committers
Committers are Contributors who have commit access to one or more of the repositories under the SproutCore project. They must work within their own branch of the project and submit changes as pull requests.  In this sense, being a Committer is not much different than being a Contributor, except that Committers can directly merge other pull requests as well as their own changes *once they have been approved by a Reviewer* and more importantly, being a Committer means a stronger relationship with the project's Reviewers and Owners, which will help the Committer write easily acceptable code.

Each Project Owner is responsible for determining who is given commit access to his or her project; however, the suggested guidelines are that the person:

* Is a Contributor.
* Has had at least five to ten pull requests accepted to the project.
* Has included quality unit tests with each bug fix or feature addition.
* Has demonstrated a understanding of the architecture of the project.
* Has shown a commitment to documentation.
* Has demonstrated good judgment and collaboration skills.

The Project Owner can appoint as many Committers as he or she feels is necessary to meet the demands of the individual project and can remove inactive Committers at any time.

### Reviewers
Reviewers are Committers who review and approve or reject pull requests.  While they should also work within their own branch and use pull requests to gather feedback on their own changes, they are allowed to commit directly to master when the situation calls for it.  This would include minor code tidying and critical bug fixes. But primarily, they are charged with reviewing requests to ensure that the new code meets the [Code Contribution Guidelines](https://github.com/sproutcore/sproutcore/wiki/Code-Contribution-Guidelines) and meets the goals of the project.

Again, each Project Owner is responsible for recruiting appropriate Reviewers.  A suggested guideline is that the person:

* Is a Committer.
* Has had at least 30 to 40 pull requests accepted to the project.
* Has included quality unit tests with each bug fix or feature addition.
* Has demonstrated a thorough understanding of the architecture of the project.
* Has shown a long-term commitment to documentation and community assistance.
* Has demonstrated excellent judgment and collaboration skills.

The Project Owner can appoint as many Reviewers as he or she feels is necessary to meet the demands of the individual project and can remove inactive Reviewers at any time.

### Project Owners
Each repository within SproutCore has a Project Owner in charge of guiding the direction of that individual project, and responsible for selecting Committers and Reviewers who get commit access to the repository.  Most projects will have only one Project Owner, but sufficiently large projects may have two or more owners.

If you have created a project that you feel should be part of SproutCore, you will need to get a Core Team member to sponsor your project.  If two-thirds of the team votes for including your project, it will be added and you will become the Project Owner.

## Leadership Roles
Alongside the tiers of developers, there is also the SproutCore Core Team.  The purpose of the Core Team is to drive the entire SproutCore ecosystem in a positive direction.  This includes supporting the community, promoting the project and providing leadership to the Project Owners.  As this is a leadership role, not a technical role, Core Team members may come from any walk of life, but many Core Team members will also act as Reviewers and Project Owners.

### Core Team Members
Core Team members should demonstrate a strong vision, commitment to the project, good judgement and a willingness to invest the time necessary to guide the long-term success of the project. Core team members are expected to participate in weekly meetings and email discussions, help promote the project and mentor new contributors. They work closely with other team members to help nurture the community as well as to care for the code.

Any person may be promoted to the Core Team with a two-thirds majority vote from existing members.  The person will of course have shown the qualities described above and have already invested significant effort in promoting SproutCore.

### Administrators
SproutCore has administrators responsible for the maintenance of the open source collaborative effort.  The administrators' primary role is as project manager: scheduling meetings, gathering proposals, recording minutes and bringing issues to the attention of the various project owners.  Some administrators also have administrative access to the various assets that have been acquired under the SproutCore name over the years, such as the github account and the [sproutcore.com](http://sproutcore.com) web hosting and domain hosting accounts.

Any Project Owner or Core Team Member may volunteer to act as Administrator; however, only Core Team members will also get access to the SproutCore accounts.  The current Administrator must find a replacement if they are unable to fulfill their duties.

## Conclusion
Please note that SproutCore is not a "hobby" framework.  That is, SproutCore is a well-tested mature framework that companies choose to create fast, stable and multi-browser/multi-device web applications that their livelihoods depend upon.  Of course, hobbyists can also fully utilize SproutCore for their own projects, but as a community effort, what this implies is that the bar to entry for contributions has been steadily increasing.

If the reviewers are doing their job properly, you may find that contributing is a difficult task at first, because you have to consider the many consequences for each change.  If this is the case, please take it as an opportunity to grow your skills and please do keep trying.  To make it easier to contribute, the rules that contributions must follow are described in the [Code Contribution Guidelines](https://github.com/sproutcore/sproutcore/wiki/Code-Contribution-Guidelines).  As well, we will be working to split the larger projects into smaller independent projects that require less comprehensive understanding to work on.

Thank you so much for your efforts, we look forward to having you on the team!