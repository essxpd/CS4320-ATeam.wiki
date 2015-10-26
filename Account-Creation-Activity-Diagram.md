#Activity Diagram for Account Creation

![Activity Diagram](http://i.imgur.com/E7Mw4ey.png)

Account creation assumes user will be a regular, non-admin user (i.e., applicant/student). (Admins, i.e., SiS staff, will be able to "upgrade" users to SiS staff or employer account types after a user has been created.)

Users will fill out a form with their desired username, their desired password, their email and other bio-data. Once submitted, the form data will be verified as valid before continuing. If any of the data is invalid, a user will be redirected back to the form with an appropriate error message. Once past this phase, the password will be hashed/salted and all relevant data will be inserted into the database. If this fails, the user will be notified and asked to try again at a later time. If it succeeds, user will be logged in with a success notification.