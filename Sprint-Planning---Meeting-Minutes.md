[Go to most recent](https://github.com/CMPUT301F24bubble/bubbletracks/wiki/Sprint-Planning---Meeting-Minutes/#bottom-of-page)

## 2024-10-8
**Stand up w/ Alex**
* what you’ve done
* obstacles/issues
* what you’re planning to work on

* CRC and Storyboard is in the Wiki
* Alex feedback
  * add more stuff as we go for part 3 and part 4, doesn't have to be detailed or complete for design

## 2024-10-14
**Check-in for project part 2 deadline**
* Backlog good
  * Changed the thingy. added thingies.
* CRC Cards
  * Good
* UI mockups
  * not good
  * People who are free tomorrow, meet on campus 9am to help UI peeps 
 * Stick around after TA lab meeting to plan/solidify plan for part 3

Weekly meetings: Friday at 12pm

## 2024-10-15
**Stand up w/ Alex**

 * Part 2 will be marked by Tuesday
 * Part 3 - Alex on grading
    * Keep CRC cards and storyboards updated
    * Do the easiest stories first to optimize story points
 1. Addressing feedback
 2. Code base
    * Functional app, matches progress
 3. Code documentation
    * Include headers saying what they do; use CRC cards
    * Include collaborators
    * Indicate known issues/incomplete functionality to TA
    * Javadoc
 4. Test cases
    * No requirement for coverage, just something sensible that runs
    * Could be 1 person assigned to this
5. Object-Oriented Design
    * UML diagram
    * Don’t need to be too detailed about collaborators/descriptions
    * Diagramming should be self-explanatory ideally
6. Backlog
    * Copy screenshots from mockups to issues
    * Remember to update status; assign issues
7. Update storyboard/UI Mockup
    * Add or remove as necessary
8. Sprint planning and reviews
    * Show which user stories are in progress, completed (e.g. half of them)
      * Make sure this is public
    * Incorporate into Github
    * Weekly meetings 👍
    * Things you’ve finished👍
9. Demonstration (to TA)
    * Everyone has to talk
    * Slides a plus (practice for part 4 demo)
10. Tool use
    * Use github
    * “get those commits going” 👍

**Post-TA Meeting**
 * Assigning tasks
 * Start with low-story point, high risk tasks
    * We assigned user stories in a backlog document (update: the backlog document contained story points and risk level in a table alongside an assignee; we migrated it to the project board)

## 2024-10-18
**Weekly meeting**

Everyone
 * Keep UML updated
 * Assign yourself to your user stories
 * Write tests maybe

Gwen
 * Made the android studio, empty class files
 * Also doing the QR code scanner

Chester
 * On the exam crunch
 * CRC has database connectors, UML does not
   * Gonna merge some CRC cards
  * Will make a Team Bubble Google drive

Zoe
 * Should Entrants extend a User abstract class? Or should Organizer and Admin inherit from Entrant?
    * Ask Alex
 * lskdfj will do my user stories
    * might be naive implementations

Sarah
 * On the exam crunch also
 * Doing 1.05.02 and 1.05.03  
 * Will check in on Saturday Oct 19, 2024 @ 4, due date of: Sunday Oct 20, 2024 @ 4.

Erza
 * Also chillin
 * Will add functionality to sample from the waiting list
   * working on lottery system
 * Will look into notifications

Samyak
 * Chillin
 * Aiming to have QR code done Tuesday, may need until Wednesday

## 2024-10-22
**Stand-up with(out) Alex** (we couldn't hear each other to take meeting minutes)

Zoe
  * Not done, still acclimating to all of it
  * Profile page UI exists, is built on default project fragments
Chester
  * Lottery system has necessary functions; they're unused
  * Stuck on how to get stuff from the fire base
    * Asynchronicity causing issues
Gwen
 * Cancel entrants exists
   * Did work on Chester's branch
 * Able to sign up to events
 * Cool XML stuff

Samyak
  * Will be done by Friday

Erza
  * Basically finished user story, but have a bug
  * Not hooked up to database yet

Advice from Alex
 * Focus on collectively understanding the database (soon)
 * Because we're assigning by user stories, all tasks include front end, controller, and backend
 * Talk to each other more
 * Don't assume other people have a better idea on how to implement something; if you have an idea, just do it
 * Add information to user stories in the backlog
 * Part 2 feedback
    * CRC cards: indicate fragments so we can reuse them (ex. event list accessed by both entrant and organizer)

## 2024-10-25
**Stand-up**

Zoe
 * Closed Chester's PR and prepared the meeting agenda :)
 * Work blocks/pair programming would be helpful, a bit lost
 * Constructor for entrantDB
 * Add priority and story points to the project board
   * Migrate meeting minutes and the other thing

Erza
 * Midterm season baby
 * Awaiting new assigned tasks

Gwen
 * Chillin
 * Will do some work on Sunday
 * Scheduled a 9am meeting to discuss CRC cards and program flow

Sarah
 * MIDTERM SEASON BABEY
 * To-do: _join the organization_
 * Planning to go to TA hours for help

Chester
 * User stories effectively done
 * Unsure about how to chain between views and pass information
   * Navgraphs???

Samyak
 * Basic event page, QR code generation
 * Unsure how to use database
   * new EntrantDB works

**Agenda**
 * Assign new tasks
    * This can be self-directed
 * Do we want to migrate to the github?
   * e.g. meeting minutes, team values, that one project backlog google doc we have

## 2024-10-29
**Standup with Alex**

Gwen
 * XML files galore
 * Blocked on buttons

Zoe
 * Started on profile; entering data is mostly functional
    * Need to attach to database
    * Taking notification toggle story
 * Will migrate meeting minutes to GitHub and indicate our halfway-point stories to complete

Chester
 * Finished user stories for lottery stampling
 * Decided to user an asynchronous firebase get method
 * Going to work on the screen before lottery sampling

Alex's feedback
 * We're on pace :)
 * We should review our user stories; keep in-progress stories updated on GitHub

**Agenda**
 * Group programming session in CSC 1-40

## 2024-11-01
**Stand-up**

Zoe
 * Migrated the meeting minutes to GitHub, added a placeholder function to get the current device ID
 * A bit exhausted since our Tuesday work block
 * Need to:
    * Connect the user profile to the database with Chester's new function
    * Merge with main
    * Figure out how to effectively implement that getDeviceID method in mainActivity
    * Gonna do the notification toggle user story
      * A boolean connected to the UI checkbox on the profile page.

Erza
 * Working on notifications
 * Two ways: Android studio vs database
 * Android not working, now looking into using the database
 * Need to:
    * Search permissions
    * More on notifs user stories

Gwen
 * XML files yay
 * Need to
    * Will write documentation of all the different files for others to use on git
    * Focus on just getting the scratch of everything done rather than aesthetics
    * Help with UML when done
    * Write out discussion forum post for firebase payment
 
Sarah
 * Lots of homework, haven't finished work
 * Don't know how to format everything, which database relates to where
 * Need to
    * Finish the user stories by Saturday
    * User Stories: Entrants accept and decline invitations
    * Check Firebase lab

Samyak
 * Image uploading for event creation, works!
 * Firebase image issues
 * Need to do:
    * Geolocation issues
    * Figure out how to store images (have to put in a payment)

Chester
 * User stories done! Not merged yet. Can see a list of events to host!
 * Some tests code done
 * Calendar class for dates
 * Need to do
   * Edit events user story?


**Agenda**
 * User story timeline review
 * Use calendar class
 * Look into discussion forum for firebase payments
 * Walkthrough on the app - Tuesday

## 2024-11-05
**Stand-up with Alex**


Everyone work on 
 * Javadoc comments
 * UML 
Gwen
 * Finished all the XML files (at least drafts) for all halfway US
    * Comments on what they do
    * Storyboard/Mockups have changed, will update
    * Include User Story numbers

Sam
 * Finished his event creation user stories, correlates to other ones user stories
    * Will work on QR Scanner
   
 
Zoe
 * Added actual GUID; user profile updates database;
    * Still need to hook up the current user (dependent on database)

Chester
 * Doesn't know
 * Puto

Zoe gave up on meeting minutes. Its so hard to hear in here.

Alex
 * Finish everything for Friday, besides demo/demo materials
 * Testing and documentation (JavaDoc) are worth a lot, as are UML
    * This is separate from functionality
 * Hook up the app so he can mark it easily

Ursa
 * Notification stuff

## 2024-11-08
Project Checkpoint Meet-up

1. Addressing feedback
2. Code base
    * Functional app, matches progress
3. Code documentation
    * Include headers saying what they do; use CRC cards
    * Include collaborators
    * Indicate known issues/incomplete functionality to TA
    * Javadoc
4. Test cases
    * No requirement for coverage, just something sensible that runs
    * Could be 1 person assigned to this
5. Object-Oriented Design
    * UML diagram
    * Don’t need to be too detailed about collaborators/descriptions
    * Diagramming should be self-explanatory ideally
6. Backlog
    * Copy screenshots from mockups to issues
    * Remember to update status; assign issues
7. Update storyboard/UI Mockup
    * Add or remove as necessary
8. Sprint planning and reviews
    * Show which user stories are in progress, completed (e.g. half of them)
      * Make sure this is public
    * Incorporate into Github
    * Weekly meetings 👍
    * Things you’ve finished👍
9. Demonstration (to TA)
    * Everyone has to talk
    * Slides a plus (practice for part 4 demo)
10. Tool use
    * Use github
    * “get those commits going” 👍

 * Bugs
    * Profile Update doesn't do first and last name, has null for waitlist
    * scanner have no back button

## 2024-11-15
Sprint Retrospective

* **Part 4 due Nov. 29**
* Presentations immediately follow

Zoe
 * Lesson learned: don't underestimate how long things take
 * We have a working app!
 * Friday sucked but that's group projects

Chester
 * Get more done before deadline (user stories working)
 * Leave time to polish
 * Share the load more evenly
 * App is okkkayy

Gwen
 * More of a buffer before deadline 
 * Preferred more days to work together
   * more collaboration
 * Wanna get in on user stories
 * Stick to deadlines for real for real
 * Incentives system?

Sam
 * Happy with US, not with Java testing that wasn't done
   * Lesson learned: don't underestimate how long testing takes
 * Communication 🌈

Erza
 * Thursday Friday was a blur of mundane UML/JavaDocs
 * Improve with self deadlines
 * Pay attention to the auxiliary stuff

Overview
 * Everyone do their own UML/JavaDocs; don't accept PRs if they don't have them
 * MVC architecture? Ask Alex
 * Friday sprint start/stops
 * Work blocks Thursday mornings (Gwen before 2, Zoe 11-12:30)
 * Demo on a phone on Tuesday

Tasks

Zoe
* Start presentation

Gwen
 * Work on Presentation

Erza
 * Work on presentation

Everyone
 * Rehearse demo Monday night

For assignment of user stories, see project backlog

## 2024-11-19
Demo and general meeting

Zoe
 * Worried abt finishing profile pictures - lets move our US deadline to Tuesday?
 * 

Chester
 * Will be done by Friday anyways
 * Adding a field for geolocation

Gwen
 * Still on the Admin-delete-powers stories

Sarah
 * Separation of admin, organizer, and entrant in UI
 * US. Admin can browse events
 * General UI tweaks

Sam
 * Also benefits from moving to Tuesday (done on Saturday?)

Erza
 * Notifications
 * Entrant can receive, just need Organizer to send

## 2024-11-22
Sprint meeting

Zoe
 * I don't deserve my smile cookie
 * Can't do Friday workblock
 * Added attribute, started dashboards but need to hook them up

Sarah
 * Big assignments/quizzes, still working
 * Workblock sunday? Brown Butter Cafe?

Erza
 * notifications! Woo!
   * edge cases dubious
 * Working on testing

Gwen
 * Delete functionality is done! Just need to hook up to browsers

Chester
 * Wants to clear the data base
 * Finished user stories about geolocation
  * Simultaneously more and less work than expected
  * Entrants are geo-located
 * Available to work on other user stories or bugs

## 2024-11-26
Lab/Sprint meeting

Chester
 * turned Hosted Events into an activity
 * uh the writer had technical difficulties here

Gwen
 * Can delete things, not images, waiting on other stories for implementation

David
 * looked into the codebase, checked back log
 * will work on profile pics (yippee)

Sarah
 * Has some views
 * Need to add Gwen's delete function
 * Need help with events and what happens when the QR code is deleted
 * Set events to the default image (to delete it)

Sam
 * Facilities page exists, changes to manage facility after 
 * Can update event poster

Sarah
 * Notifications done
 * Was waiting on Alex; 

Zoe
 * Done separation of roles
 * Not started profiles

## 2024-11-29
Sprint Meeting

 * Meet on Monday after 4(?) to practice demo, check cables

Zoe
 * Did the separation of roles
  * Needs to set the role to organizer when creating facility
 * Nothing on profile
  * Will try so hard to finish profile today
  * Want to work on animations and app icon
  * Need to add Gwen's delete button (delete from actual storage?)

Erza
 * Focused on other stuff since Tuesday
 * 2/6 US done
  * Need to ask if we need custom notifications; automatic ones are good
  * Verify if we need custom notifs or if Hazel said no

Sam
 * Uh, what did I do
 * Finished all user stories, and javadocs and UML
 * need to PR, then free
 * fixed event bug, helped Zoe finished up separation of roles
 * Need an edit facility
 * Help zoe with profile

Gwen
 * Functions exist for real for real
 * Changed a facility to a browser
 * Made things pretty
 * Can't delete things
  * Zoe is sorry

Chester
 * Worked on invitations; had bugs w textviews (didnt display correctly)
  * Now its not weird! Cringe is dead, Chester
  * Shows declined, when you're invited, registered.... unless it doesn't? Need to check
 * Below events show time and location
 * When you click update button, you had to click twice, bc it didn't update after giving permissions
 * Can't join events twice
 * Need to PR; UML and JavaDocs
 * Wanna work on bugs

Sarah
 * Finished browsing
 * Will help with profile images

Dave
 * Can't make this meeting time, but we only had the one meeting left anyways


## Bottom of page