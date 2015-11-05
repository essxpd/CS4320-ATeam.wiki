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
- Various Error pages have been implemented as well
    + 404 Page : http://a-team.cloudapp.net/testProject/CS4320-ATeam/views/404.html
    + Error Page : http://a-team.cloudapp.net/testProject/CS4320-ATeam/views/error.html