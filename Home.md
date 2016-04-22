#PixelGram Project Roadmap

This roadmap assumes that the week's work is in a demonstrable state for the Thursday meeting.

##~~Week 1~~
* Introduction/Ideas

##~~Week 2~~
* Idea Planning

##~~Week 3~~
* Basic Prototype (James)
  - A starting point for the app, something that the rest of the team is able to use set up their development environment.
  - First commit

* Basic App Layout & Design (Elena)
  - Outline the basic views with a rough wireframe of each. Think about a colour scheme, overall feel.    (https://www.google.com/design/spec/material-design/introduction.html)
  - App name ideas?

* Gantt Chart (Tom)
  - Suspect this will be a constantly evolving document. Need to discuss how to best manage this.
  
##~~Week 4~~
* Visual progress on the app towards some basic functionality.
* App Name (decided: PixelGram)
* Everyone on-board with backend development

##~~Week 5~~
* Python/MySQL interaction, app should be able to interact in a basic manner with a database. (James)
* Investigate the flexibilities of Bootstrap. (Tom)
* Re-design the initial product designs to refocus on Web rather than Android. (Elena)

##~~Week 6~~
* Implement session handling, full MySQL database interaction and secure user handling. (James)
* Get everyone onboard with Python development.
* **Performance Review Week**

##~~Week 7~~
* Continued work on re-design - finalised by the week's end. (Elena)
* Investigate Pillow Imaging Library & produce a proof of concept for an image re-sizer(Tom)
* Expand MySQL capabilities with a larger range of stored procedures (James)

##~~Week 8 & 9~~
* Begin creation of user interface around bootstrap. (Elena)
* Integrate Pillow into backend. (Tom)
* Allow uploading of photos & produce a user feed to complement the profile. (James)

##~~Week 10~~
* Implement user feed extra functionality - likes (James)
* Continuation of bootstrap interface (Elena)
* SQL sample data for testing (Tom)

##~~Week 11~~
* Continuation of bootstrap interface (Elena - **First goal review**)
* SQL sample data for testing (Tom - **First goal review**)
* Implement resizing module for multiple devices (James)
* Harden app against SQL injection where needed (James)

##~~Week 12~~
* Verification of all data input (Tom)
* Merge design branch successfully with master branch (Elena)
* Set up AWS cloud infrastructure (James)

##~~Week 13~~
* Profile download functionality (James)
* Deploy to AWS (James)
* Testing/Bug fixing (All)


## Unassigned & extraneous

* Feed (Main Page)
  - Should show posts from other users that are on the user's follow list
  - May also show popular posts (above a certain number of 'likes'?)
  - Could show popular posts based on "categories", e.g. popular wallpaper tags (Cars, Landscape, Architecture)

* Profile
  - Should show all posts from a particular user.
  - Will have slight variations depending on whether it's the personal profile or another user's.
  - Sorting of some kind (?)

* Network Backend
  - ~~Needs to be platform independent (i.e. it should run on any cloud provider's systems easily)~~
  - ~~Upload photos (Manage sizing, ideally we would downscale to all smaller devices - if the user wants)~~
  - ~~Manage users (SQL database?)~~
  - Authenticate via open auth services (Facebook, Twitter, Google)