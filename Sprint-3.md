## Meeting Location/Time
* Student Center, Room 2200A
* Thursday, November 12th, 2015
* 2:00 PM to 4:00 PM

## Attendees
1. Chris Yaeger
2. Cody McCarson
3. Evan Schaffer
4. Jeremy Evers
5. Mitchell Battles

***

## Backlog from Sprint 2

1. Copy security access level portion of form - see #6 & #7
2. Admin forms - see #6 in milestone targets.

***

## Sprint 3 Milestone Targets
1. Routing after login based on security level - Jeremy
   + (https://github.com/essxpd/CS4320-ATeam/commit/8ed1e8d63228dd791e193705c10d18fb15350d8e)
2. Copy security portion of form + misc form details - Cody
   + (https://github.com/essxpd/CS4320-ATeam/commit/c045cddc78c2740e795c4fff163a8a6b41f0fa9c)
3. Formating PDF - Jeremy/Martha
   + (https://github.com/essxpd/CS4320-ATeam/commit/8ed1e8d63228dd791e193705c10d18fb15350d8e)
4. Incorporating new admin-created forms - Evan/Mitch
   + https://github.com/essxpd/CS4320-ATeam/commit/10ee35847ad8ca593dddd5c1601c9ca0d033bb24
   + https://github.com/essxpd/CS4320-ATeam/commit/31caf732113c1a3b7e0017259462a6e9dc097d62
5. Logger - Chris
   + https://github.com/essxpd/CS4320-ATeam/commit/63ca00825a98d1312d3dfa295c6a7ccdcb1c8ee0
6. Flesh out admin page
   + Edit/remove existing forms - Evan
       + https://github.com/essxpd/CS4320-ATeam/commit/31caf732113c1a3b7e0017259462a6e9dc097d62
   + Search functionality - Chris
       + https://github.com/essxpd/CS4320-ATeam/commit/1eb70ad66dca29cc1d95b96d9ab3dcd1e8663f2d
   + Accept/reject employer-approved forms - Jeremy/Cody
       + https://github.com/essxpd/CS4320-ATeam/commit/8a307cc9bf7e8b3e368b63f2d68f6792d89dc7ea
       + https://github.com/essxpd/CS4320-ATeam/commit/6832e7101a2417957bdad15922a4f6ecf1ff7ac2
7. Employer page
   + Accept/reject submitted forms - Jeremy/Cody
       + https://github.com/essxpd/CS4320-ATeam/commit/8a307cc9bf7e8b3e368b63f2d68f6792d89dc7ea
       + https://github.com/essxpd/CS4320-ATeam/commit/6832e7101a2417957bdad15922a4f6ecf1ff7ac2
8. Unit Testing
   + w/ QUnit (https://qunitjs.com/) - Mitch
   + https://github.com/essxpd/CS4320-ATeam/commit/74ebbf7cd78f4f40fc2a28fc53a68e0bcf4a5bca
9. Styling, Final Touches - Martha
   + https://github.com/essxpd/CS4320-ATeam/commit/8f990a86b13e45ea97c8a7dd1f84fd8098c19dbc
10. Form Page - Martha
   + Check for blank form. Reject if only bio-data.
       + Backlogged to Thanksgiving Break
   + Back button (maybe on other pages too)
       + https://github.com/essxpd/CS4320-ATeam/commit/8f990a86b13e45ea97c8a7dd1f84fd8098c19dbc
11. Better error reporting - Chris
   + Give user better feedback on mistakes/error
       + https://github.com/essxpd/CS4320-ATeam/commit/d2715446cef8725c0e1474cc013cfdcac116e1e9
12. If done with all of the above:
   + E-signatures: [TBD]
   + Additional cosmetic work: [TBD]
   + SysAdmin Page: [TBD]
13. Party button - Martha
   + https://github.com/essxpd/CS4320-ATeam/commit/c433735febb96f98083baac2fd12b1b1a566ba76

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
  + Username: 104, Password: Ateam4320
    * Employer in Journalism department
  + Username: 105, Password: Ateam4320
    * Applicant in Journalism department
- Login page can be viewed here
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/login.php
- Main Document can be viewed here (Applicant/Normal User is the default currently)
    + http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/
        * It is successfully passing "real" data back and forth to a MongoDB
        * User "bio" data is being retrieved from a MySQL database
    + The normal user landing page greets the user and displays their FERPA score plus their previously submitted forms. Click on the text, "Forms Listed by Date Submitted," to toggle the accordion drop-down.
        * By clicking on the fill out form button the user can fill in a new SiS form.
             + Inside the form, the remainder of the user's bio data is printed at the top to be submitted along with the user's responses.
             + Once submitted, the data is inserted into the MongoDB and the user is redirected back to the landing page where they can view their most recent submission. The submission list is sorted by date.
             + If you click on one of the previous submissions, you will be redirected to a PDF version of the document (currently very simplified) to print/download.
             + You must select which application you are requesting a form for and based on which application is selected, different security levels will be shown.
        * If the user's FERPA score is below 85 then that link will, instead, be to take the FERPA quiz again.
    + Log in as user 101 to view the admin page
        * The admin can edit/remove created forms
             + Please don't remove the MyZou forms or else we will have to reload them
        * The admin can create new forms
             + Either click on the button at the bottom of the page or go to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/createForm
             + Admins can select which application they would like to create a form for (MyZou would be an example)
             + They create forms by designating roles for different security levels and what they let you view/update.
        * The admin can search all users submitted applications. 
             + Ex: type 103 in the search bar to see all of user 103's form submissions and bio data.
             + You can click on the form results to generate a .pdf
    + The Employer user can be found by logging in with user 102 (automatically redirects to that page) or going to http://a-team.cloudapp.net/testProject/CS4320-ATeam/#/employer (Not currently restricted to non-employer. WIP)
        * The employer can view forms made by applicants in their department (opens them in a pdf view)
        * The employer can choose to approve these forms, removing them from this list. It is then viewable on the admin page where they can then choose to approve it. The approval status is added to the pdf page for print.
    + Login to mySQL to view the log
        * From the command line navigate to /home/ateam/A-Team.cloudapp.net/public_html/testProject/CS4320-ATeam/ and enter "mysql -u root -p -h localhost testAuth" then use the password "Ateam4320"
        * Once inside mySQL command line type "select * from log where SSO = 103;" and you will be able to view all logged actions. Replace "103" with whatever user you want to search for, or, you can type "select * from log;" to view all logged actions.
        * http://a-team.cloudapp.net/testProject/CS4320-ATeam/testing to see the QUnit Testing