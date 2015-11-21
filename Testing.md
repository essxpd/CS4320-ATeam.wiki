# Testing scenarios documented

## Sprint 1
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

## Sprint 2

* Sprint 1 Testing still applies... Plus...
* PDF Printing
  * Tested that the correct data is generated into a PDF when a previous submission is clicked.
  * Tested that the PDF’s generated from the admin page use the correct users data.
  * Tested that the correct forms are pulled when an SSO is submitted in the admin page.
  * Made sure update or view are printed as requested by the user.
  * Assured correct format was maintained for the pdf.
* Form View
  * Ensured User was properly redirected to landing page to avoid multiple identical submissions.
* Employer View
  * Tested that the forms were generated and pulled down correctly.
  * Tested that only forms from the users department are pulled down so that employers cannot see applications for other departments
  * Tested that logging in as an employer automatically redirects to the employer page
* Admin View
  * Tested that the forms cannot be created without proper fields being filled out.
  * Tested that when new forms are created and the update option is checked for a security role, the view option will also be checked.
  * Tested that newly created forms were properly being pushed to our DB.
  * Tested that newly created forms were being displayed on the admin page with the correct key value for our DB.
* CSS
  * Tested the CSS using Chrome's Developer Tools. Tested on various sites to make sure CSS was functional, and started working on scaling the new features to suit mobile layouts. However, this feature has not been fully implemented, and will continue to be fleshed out until everything is working properly during Sprint 3.
  * Again, worked predominantly in Bracket's 'Live Demo' feature to monitor CSS changes. 
  * Near the end of Sprint 3, a user demo group (aka people who haven't seen the webpage before) will be brought to test the site and its functionality.

## Sprint 3

* Sprint 1 & 2 Testing still applies... Plus...
* General
  * Tested that website loads correctly in FireFox.
  * Tested that website loads correctly in Google Chrome.
  * Tested that website loads correctly in Safari.
* Login
  * Tested that when an incorrect username or password is entered you are not sent to auth.php
  * Tested that you are not able to login with anything other than a valid users account.
  * Tested that you are not able to manually redirect to any other page without logging in.
* Admin
  * Tested that only admins are able to access the admin page.
  * Tested that when an admin signs in they are sent to the admin home page.
  * Tested that clicking "Home" you are still sent back to the admin home page.
  * Tested that the correct users data is returned from the database when searching for a user.
  * Tested that when a invalid user is searched an error message is returned.
  * Tested that only employer-approved forms are viewable in the "forms to approve" section
  * Tested that Create new form button will always redirect correctly, no matter what user it is.
  * Tested that form edit and remove buttons are applied to the right data
* Employer
  * Tested that only employers are able to access the employer page.
  * Tested that clicking "Home" takes you back to the employer page.
  * Tested that only forms that the employer should have access to and haven't yet approved are viewable in the forms-to-be-approved section.
* Print PDF
  * Verified that forms are showing up in PDFs correctly.
  * Tested that approval status shows correctly.
* Form Submission
  * Tested that security levels are loaded when the application is chosen 
* QUnit
  * Implemented QUnit for unit testing scenarios (from the creators of jQuery)
  * Tests for MongoDB return integrity using XHR