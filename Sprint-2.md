## Meeting Location/Time
* Student Center, Room 2200B
* Thursday, November 5th, 2015
* 2:00 PM to 4:00 PM

## Attendees
1. Chris Yaeger
2. Cody McCarson
3. Evan Schaffer
4. Jeremy Evers
5. Mitchell Battles
6. Martha Weilert


***


## Sprint 2 Milestone Targets

### Re-Initialization of the DML
1. Finish implementing form data - Mitch
   + https://github.com/essxpd/CS4320-ATeam/commit/bebf9bb1871b10a7f8f7cbebfe5ed24eb7649568

### Continue working on functionality
1. Login Controller - Mitch/Cody [XP]
   + https://github.com/essxpd/CS4320-ATeam/commit/fec3d50c67b1bd0ede2ab25dc77cee38f00575c1
2. Routing (Fix app.js) - Cody
   + https://github.com/essxpd/CS4320-ATeam/commit/b547ef529eba51adeedacadd13b0c5759dc49476
3. Generating new forms (i.e., security levels + questions) for admin
   + https://github.com/essxpd/CS4320-ATeam/commit/70b99e2264ae124f402f72c6e31b353ae6b5fa09
   + https://github.com/essxpd/CS4320-ATeam/commit/279bd94c854d7848d50c4701b4c8955128503634
4. View previous submissions - Cody
   + https://github.com/essxpd/CS4320-ATeam/commit/a54ef7f3ea6b60e0d64851ba01ad4212a35ec073
5. Search for users and user data (admin) - Chris
   + https://github.com/essxpd/CS4320-ATeam/commit/82813c1c3170b17c961c85340ee67f6551785fcb
6. Edit pre-existing forms for admin - Mitch
   + Admin forms in their entirety were backlogged to sprint 3.
7. Copy security access level portion of form - Cody
   + https://github.com/essxpd/CS4320-ATeam/commit/7ce601e1dc1d8284091217eed9c4c057a3956b37
   + [Recent changes made this defunct. Backlogged to Sprint 3.]
8. Employer view/controller - Jeremy/Martha [XP]
   + https://github.com/essxpd/CS4320-ATeam/commit/6503df97ebd98a607bdfc51c10164684737a3893
9. Print form - Chris/Cody/Mitch [XP]
   + https://github.com/essxpd/CS4320-ATeam/commit/7c59939130e883de07aecf2ecf11dd4c2a14e83d

### Styling
1. Continue styling - Martha
   + https://github.com/essxpd/CS4320-ATeam/commit/669eabb0c266ac5dfcc1d64ccdd06adf6be4dd73


***

## Testing
* https://github.com/essxpd/CS4320-ATeam/wiki/Testing

***

## Step by step instructions that allow a TA to check out the master branch

- Login Info
  + Username: 100, Password: Ateam4320
    * Regular User with < 85 FERPA score
  + Username: 103, Password: Ateam4320
    * Regular User with > 85 FERPA score
  + Username: 101, Password: Ateam4320
    * Admin
  + Username: 102, Password: Ateam4320
    * Employer-User

- Login page can be viewed here
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/login.php
        * This is currently in the middle of a regression test.
- Main Document can be viewed here (Applicant/Normal User is the default currently)
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/
        * It is successfully passing "real" data back and forth to a MongoDB
        * User "bio" data is being retrieved from a MySQL database
    + The normal user landing page greets the user and displays their FERPA score plus their previously submitted forms
        * By clicking on the fill out form button the user can fill in a new SiS form.
             + Inside the form, the remainder of the user's bio data is printed at the top to be submitted along with the user's responses.
             + Once submitted, the data is inserted into the MongoDB and the user is redirected back to the landing page where they can view their most recent submission. The submission list is sorted by date.
             + If you click on one of the previous submissions, you will be redirected to a PDF version of the document (currently very simplified) to print/download.
        * If the user's FERPA score is below 85 then that link will, instead, be to take the FERPA quiz again.
    + The Admin User is not default and can only currently be visited by going to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/admin (Not currently restricted to non-admin. Work in progress!)
        * The admin can edit/remove created forms
             + Currently these are just stubs.
        * The admin can create new forms
             + Either click on the button at the bottom of the page or go to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/createForm
             + Admins can select which application they would like to create a form for (MyZou would be an example)
             + They create forms by designating roles for different security levels and what they let you view/update. Currently these aren't being saved properly and a blank pop-up will occur if you try.
        * The admin can search all users submitted applications. This is implemented on the admin page but not well documented. It is a blank unlabeled text input.
             + Ex: type 103 in the search bar to see all of user 103's form submissions
             + You can click on the results to get a pdf
    + The Employer user can be found by logging in with user 102 (automatically redirects to that page) or going to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/employer (Not currently restricted to non-employer. WIP)
        * The employer can view forms made by applicants in their department (opens them in a pdf view)