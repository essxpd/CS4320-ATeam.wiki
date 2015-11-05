# Sprint 1

## Attendees
1. Chris Yaeger
2. Cody McCarson
3. Evan Schaffer
4. Jeremy Evers
5. Mitchell Battles
6. Martha Weilert

## Meeting Location/Time
* Student Center, Room 2200B
* Thursday, Oct 29th, 2015
* 2:00 PM to 4:00 PM

## Sprint 1 Milestone Targets

### Creation DDL
1. Create SQL file to import ERD: Chris
   + https://github.com/essxpd/CS4320-ATeam/commit/4579e3383a19145ea5da49fc79a2d3d9c7dea121

### Implement DB, seed data for development
1. Load SQL file into DB: Chris
   + N/A
2. Create test-user accounts: Chris
   + https://github.com/essxpd/CS4320-ATeam/commit/22ff43644411169c1127c04dc77557aa8fdf7f0c
3. MongoDB is done dynamically on input - no seed.

### Skeleton of UI fully developed + Logic
1. Login/Logout FrontEnd Controller/Views: Jeremy
    + https://github.com/essxpd/CS4320-ATeam/commit/46aa26615ee08f208a00132d1b0f80d67f50b349
2. Landing Page FrontEnd Controller/Views: Mitch
    + https://github.com/essxpd/CS4320-ATeam/commit/093cdf85fb5aa0510098fd193c6369545ae094a9
3. MyZou Request Form View: Mitch
    + https://github.com/essxpd/CS4320-ATeam/commit/093cdf85fb5aa0510098fd193c6369545ae094a9
4. MongoDb Scripts: Mitch
    + https://github.com/essxpd/CS4320-ATeam/commit/d4e65cac7edd8d0310ca534a4d77973f90c0186f
5. MyZou Request Form Controller/Views: Cody
    + https://github.com/essxpd/CS4320-ATeam/commit/24c5e43812d1c4acff78f64201d6ce3822053ac4
6. Login/Logout PHP Scripts: Chris and Jeremy
    + (logout) https://github.com/essxpd/CS4320-ATeam/commit/556f92854daaf7dcab5cd94fb19351950f68bc65
    + (login) https://github.com/essxpd/CS4320-ATeam/commit/8adaf60186f7ce62756b3a8972463a3f253bcee1
7. Bio-Data PHP Script: Chris
    + https://github.com/essxpd/CS4320-ATeam/commit/6a7d2fb8c180ca8ea77fe2fa9f109fff6ae532c0
8. Admin Page: Evan
    + https://github.com/essxpd/CS4320-ATeam/commit/4ba382a77338bf73bc5b703fe2e3ba1b81b4a395
    + https://github.com/essxpd/CS4320-ATeam/commit/5462cc0c486276ad434f6c967c67de34e6fdb239
    + (added form builder plugin) https://github.com/essxpd/CS4320-ATeam/commit/d718f45f55bcc01768088747ac0ef6a5ccc6d6ea
9. 404 Page: Evan
    + (Added page) https://github.com/essxpd/CS4320-ATeam/commit/86f07c6241d9edbf3fb759f48e1f9fec75e6ee88
    + (Set up routing) https://github.com/essxpd/CS4320-ATeam/commit/ca760f395e0872dbc38c72e2b5afdfcfd1b532d3
10. Error Page: Evan
    + (Added page) https://github.com/essxpd/CS4320-ATeam/commit/86f07c6241d9edbf3fb759f48e1f9fec75e6ee88
    + (Set up routing) https://github.com/essxpd/CS4320-ATeam/commit/ca760f395e0872dbc38c72e2b5afdfcfd1b532d3
11. CSS/Flushing Out UI: Martha
    + main.css https://github.com/essxpd/CS4320-ATeam/commit/0746db228bcbbf4bfa2a6f0192767e792ef5760a
    + login.css https://github.com/essxpd/CS4320-ATeam/commit/e5a7fd49a0ee6691bd197042eeceb10a2777406a
    + 404 and error.css https://github.com/essxpd/CS4320-ATeam/commit/8c612e94dbb000330e52ae02b94d745506782613
    + applicant.css https://github.com/essxpd/CS4320-ATeam/commit/343f136d9ac85f013be5109ab41cf8f92c0a79a3
    + form.css https://github.com/essxpd/CS4320-ATeam/commit/824003176c1ff37ee75036d45231a2238e321f37

### Testing scenarios documented
* Aim/Goal:
    * SQL Database Testing
        + SQL Penetration Testing
        + Login Pseudo-User Testing
    * Mongo Database Testing
        + Mongo Penetration Testing
    * Framework has pre-packaged error suits for many functionalties
        + e.g., Route Providing, scope variable control, etc..
    * Integration Testing Still needs to be done for all of the PHP scripts.
    * Regression and Integration Testing is currently being performed on the login scripts
* Practical Testing for Sprint 1:
    * Main.js
        + Tested whether body's links would change based on ferpa score. Tried page view with ferpa < 85 and ferpa >= 85. Views changed. You get a link to take the ferpa if < 85. If > 85, you can go to the form page.
        + Tested mongo insertion by displaying results to console. Everything seems ok.
        + Used dummy data to test that previous forms were able to be displayed. Created a javascript object called prevForms. Seems ok.
        + Used alerts and console.logs to test function/button stubs e.g., downloadForm.
        + Tested ngHide and ngShow to see whether view was being changed based on, say, whether the user wanted to copy their security or answer security questions. Toggled from true to false and vice-versa.
        + Tested display of security level questions with dummy data object securityLevels. Stubs are printing but it isn't finalized.
        + Implemented a saveError that displays if fields are left blank. Tested by leaving the fields blank then submitting. Works!
        + Tested if previously created forms would show up on admin. Uses dummy data rather than pulling from the DB at the moment. These forms also have functioning download/edit/remove function stubs that are called when pressed as well.
        + Tested functionality of redirect functions to make sure they all work as intended. Examples include error page, 404 page, etc
        + Tested bio data was successfully being passed to admin pages
    * Model
        + Tested MongoDB connection - there is no user to data to connect to MongoDB, only localhost is needed, and the PHP driver comes with pre-packaged Error handling and error checking suites, after an examination of the error log all is well with the connection and with the PHP driver
        + Tested Data input into Mongo, JavaScript objects are successfully stored no matter the object.
        + Tested Retrieval of JavaScript objects from Mongo as well as JSON Encoding. Retrieval is successful if the script is passed a pawprint. If the pawprint does not exist in the database then nothing is returned.
        + Tested RESTful aspects of the script, data cannot be stored by any means other than POST and data cannot be retrieved by any other means than GET, and other HTTP variables do not execute any database transactions, ensuring the stability of the database
        + Tested that dbconnect.php will successfully make a connection to the database for the page it is included in.
        + Tested the salt and password hash correctly matches what is stored in the database allowing you to login. 

    * Form Builder
        + Tested whether the create form page would save as json. The saved forms are currently being dumped into the console via json objects but will soon be dumped into mongo.
        + Tested if forms could be reloaded via javascript from dummy saved data. Will eventually pull from data from DB.
    * CSS
        + Tested using Google Chrome’s Developer Tools Console to make sure that A-Team CSS was not conflicting and was working well with Bootstrap. Tested in mobile to make sure layout was readable on phone and responsive features were working as expected. Used Developer Tools Console to double-check that CSS files were linking properly to their destination for the final merge into master.
        + Also worked in Brackets text editor to set up ‘Live Demo’ option in order to dynamically test CSS additions.
        + Appropriate testing to flesh out UI and format involved navigating through web pages and inspecting/rearranging elements that appeared confusing or out-of-place. At a later date this will be tested again by demoing the later sprints to a user group who has not previously seen our web app before and examining how they navigate through it.

### Step by step instructions that allow a TA to check out the master branch
- Login page can be viewed here
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/login.php
        * This is currently in the middle of a regression test.
- Main Document can be viewed here (Student user is the default currently)
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/
        * Dummy Data is being successfully passed back and forth via MongoDB
    + The Student User page shows some of the user's bio data
        * By clicking on the fill in form button the user can fill in a new SiS form.
             + Inside the form there are a number of options that can be selected, dummy data is being supplied 
                  currently
             + All data interacting with MongoDB can be viewed in the Developer Tools Console included in your Web   Explorer of choice
             + Upon hitting the submit button all of the form data will be uploaded to MongoDB
        * If the user's FERPA score is below 85 then that link will, instead, be to take the FERPA quiz again.
        * The user can view all previously submitted forms, these are pulled down directly from MongoDB
    + The Admin User is not default and can only be visited (currently) by going to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/admin
        * By clicking on the created forms the user can see previously created forms
             + Options are presented for the user but have only been implemented via stubs
             + Dummy data is currently being used, but will soon be pulled from MongoDB
        * By clicking the 'Create new form' button, the user will be redirected to a page where they will be able to create and save new forms.
             + This page has only been partially designed as it was not a part of this sprint.
- Various Error pages have been implemented as well
    + 404 Page : http://a-team.cloudapp.net/testProject/CS4320-ATeam/views/404.html
    + Error Page : http://a-team.cloudapp.net/testProject/CS4320-ATeam/views/error.html