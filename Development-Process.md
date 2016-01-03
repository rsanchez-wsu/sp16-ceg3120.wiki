# Introduction

This page documents the process via which project development will be executed.  Given the large number of participants, it is critical that all project work be captured and documented in a manner which allows for effective management, collaboration, and to prevent duplication of effort.  The instructor has experimented with varying approaches in the past in an effort to find a balance.  The difficult chiefly lies with the fact that students are effectively only working on the project part time and tend to be unfamiliar with the many software project management solutions in the marketplace, while large projects benefit from a sophisticated management approach and full-time participation.  Additionally, one of the course learning objectives is to have students largely determine the project direction for themselves, rather than having it dictated by the instructor.  To that end, the lightweight approach documented in this wiki page has been developed.

The approach documented here incorporates aspects of several development approaches or methodologies which can be considered part of the [Agile family](https://en.wikipedia.org/wiki/Agile_software_development) of methodologies.  Specifically, the approach described here takes advantage of the frequent face-to-face meetings of the class to maximize the rate at which milestones can be completed.

The development process that will be used for the class project has several key aspects:

* It uses GitHub only (i.e., no additional or external project management tools are required)
* It is focused at the team level (i.e., a group of 5-6 developers)
* It is designed to give the instructor insight into the daily progress of each team and the project as a whole
* It is designed to allow each team to organize its work in a manner most suitable for its members

# The General Flow

Each week each team will be required to establish a development milestone.  The milestone will be created in the project's GitHub issue tracker and reviewed by the instructor, who may approve it as is or request/require changes.  The team will create and link issues to the milestone and update the issues as work proceeds.  Once a week during the Wednesday class meeting, each team will discuss their progress over the prior week, to include specific issues worked, and planned work for the next week.

# Milestones

Each milestone will be roughly equivalent to a [user story](https://en.wikipedia.org/wiki/User_story).  It is necessary that each milestone be worded in such a way that someone other than the developers implementing the functionality can verify that the milestone was properly and completely implemented.

In order to create a milestone, visit the project [issue tracker](https://github.com/rsanchez-wsu/sp16-ceg3120/issues) and click _Milestones_.

Give the milestone a descriptive title, such as:

**Team 1: Present new database connection wizard**

Give the milestone a description, such as:

_As a user, when I click "New Connection" on the menu, I want to be presented with a wizard that will progressively step me through the process of creating a new database connection.  It should request all the necessary connection details, ask about any special configuration options given the type of database to which I am connecting, and ask whether to remember my access credentials so that I don't have to enter them again._

To learn more about GitHub milestones and how they work, please consult [the documentation](https://guides.github.com/features/issues/).

# Issues

Once a milestone has been established, it will be necessary to create one or more issues that will be used as a means of documenting the work that needs to be done and chronicling its completion.  It is important that issues be created to capture the full scope of the milestone as originally stated, even if it becomes apparent that not all the work can be accomplished by the deadline.

When an issue is created, it should contain a detailed description of the specific work which needs to be done.  The work can be coding, but it can also be design work, writing documentation, testing, etc.  Each issue needs to be assigned to a specific milestone and tagged with several labels identifying which team owns it, the current state of the issue, the type of the issue, and the priority of the issue.  The specific labels are described in the next section.

Whenever any work is done on the project it must correspond to an issue in the issue tracker.  If work needs to be done and there is no issue documenting the need for that work, create the issue, assign it to a milestone, and apply the appropriate labels prior to commencing work.  When specific coding is done in support of an issue, it is necessary to mention the issue by number in the Git commit message.  Once the commit is pushed to GitHub, GitHub will automatically link the commit to the specified issue.  This ensures that there is traceability between commits and issues.  It should be a rare occurrence for a commit to occur without mentioning an issue in the commit message.

To learn more about GitHub milestones and how they work, please consult [the documentation](https://guides.github.com/features/issues/).

## Label Descriptions

The issue labels are divided into categories.

* state-todo: This label is applied to an issue on which work has not yet begun
* state-inprogress: This label is applied to an issue once work has begun
* state-80percent: This label is applied to an issue once work is near completion
* state-awaitingverification: This label is applied to an issue once work is complete and verification is required by the originator, team lead, or another developer
* state-done: This is applied once an issue has been verified and no additional work is required

* type-bug: This label is applied to an issue that captures a defect in the functioning of the software
* type-task: This label is applied to an issue that captures a specific thing that needs to be done (e.g., implement a new feature, write some documentation, test something, etc.)
* type-enhancement: This label is applied to an issue that captures a specific enhancement that needs to be performed (e.g., update to a better cryptography library, reduce the memory footprint, etc.)

* priority-low: This label is applied to an issue that would have little to no impact on milestone completion if left unaddressed, the impact, if any, can be trivially worked around
* priority-medlow: This label is applied to an issue that would have a minor but noticeable impact on milestone completion if left unaddressed, the impact can be trivially worked around
* priority-med: This label is applied to an issue that would have a very noticeable impact on milestone completion if left unaddressed, the impact may have a work around but is problematic for the user
* priority-medhigh: This label is applied to an issue that would have a major impact on milestone completion if left unaddressed, there may be a workaround but it is exceptionally burdensome and not acceptable for wide use
* priority-high: This label is applied to an issue that would prevent milestone completion if left unaddressed

* team-[1-6]: Team-specific labels to identify ownership

There are several miscellaneous or uncategorized tags:

* duplicate: This label is applied to an issue to identify it as a duplicate of another issue; this issue is usually marked as done as well
* help wanted: This label is applied to an issue for which help would be appreciated, developers from other teams may periodically look for _help wanted_ issues to look for places to lend a hand
* invalid: This label is applied to an issue which is not valid for some reason (e.g., filed because of a misunderstanding on the part of the originator, describes work which is no longer in scope because the project is moving in a different direction, etc.)
* question: This label is applied to an issue which is specifically asking a question or for some sort of clarification, this issue likely requires immediate attention in order to prevent a work stoppage
* wontfix: This label is applied to an issue which documents a legitimate problem that will not be fixed (e.g., because of technical infeasibility, insufficient available resources, etc.)

## Issues Unrelated to Milestones

It is possible that there may be occasion to create issues which do not relate to specific milestones.  If so, then tag the issue with the appropriate labels but do not assign it to a milestone.  Examples of such issues include problems with the continuous integration server, questions about application-level architectural issues, etc.