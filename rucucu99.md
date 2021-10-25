# Online Yoga Courses Website

## User Experience-UX

### General idea: 
- To make an app that has the features of:
- Selling yoga online courses
- Users should be able to find their desired courses
- Complete a checkout and access their content.

## Project goals:
To create a online hub where user's can sign in to buy their desired best Yoga courses taught by the finest Yoga instructors on a minimul cost. 

// TODO
- Dev and business goals:

## User Stories

### Case 1:
- As a user I want to:
    - be able to register
    - be able to login
    - be able to see a dashboard with my courses inquiries
    - be able to logout
    - be able to contact the teacher or admins via form
    - be able to complete a checkout
    - be able to see the courses that I've bought

### Case 2:
- As an admin I want to:
    - be able to create, update & delete a course
    - be able to create, update & delete  teachers
    - be able to create, update & delete contacts

## Design Specifications
### General idea: 
The idea is of creating a minimal and easy navigation design with simple straight & forward checkout from the website for the user.
// TODO
- Use Flow Yoga logo for both, frontend and admin pages
- Mobile Friendly
- Minimal and clean look
- Easy navigation


## Front End Pages 
#### - Home
Navigates to Home page of the site
#### - About
Takes you the About us section
#### - All courses
Displays all courses listed on the site
#### - Single course
Shows all the details of the selected course like duration, price etc..
#### - Register
Takes you to the Register a new user page
#### - Login
Login section for an existing user
#### - Dashboard
Dashboard page for a logged in user

## Functionality Specifications
- **Manage courses, teachers, contacts and website users via admin.**
- **Display courses in app with pagination.**
- **Ability to publish/unpublish courses from Admin.**
- **About page will display all teachers dynamically.**
- **Individual course page should have fields listed below.**
- **Course page should have 3 images using lightbox.**
- **Lightbox should scroll through images.**
- **Course page should have a form to submit inquiry for that yoga course.**
- **Form info should go to database and notify teacher and admin with an email.**
- **Frontend register/login to track inquiries.**
- **Both unregistered and registered users can submit the inquiries form. If registered, can only submit one per course.**

## Course Model:
- ``teacher``
- ``title``
- ``lessons``
- ``description``
- ``price``
- ``start_date``
- ``main_pic``
- pic_1 >> optional
- pic_2 >> optional
- pic_3 >> optional
- ``is_published``

## Contact Model:
- ``course``
- ``course_id``
- ``name``
- ``email``
- ``phone``
- ``message``
- ``contact_date``
- ``user_id``

## Teachers Model:
- ``name``
- ``teacher_pic``
- ``description``
- ``email``
- ``phone``

-------------------------

## Architecture:

### Main project directory:
``yoga_app``
- This contains all core project files and static folders in it.

### Apps:
``accounts``
- This deals with the registration, login, logout and user dashboard functionalities.

### contacts:
- This deals with the user contact information and emails functionalities.

### courses:
- This deals with the general courses and individual courses functionalities.

### pages:
- This deals with the home and about pages functionalities.

### teachers:
- This deals with the teachers information functionalities.

### templates:
- This contains all the templates organized in separate directories.
- Most page templates extend from ``base.html``.
-------------------------

## Wireframes
[]()
// TODO ALL


### HOME
- mobile
- tablet
- desktop

### ALL COURSES
- mobile
- tablet
- desktop

### ABOUT
- mobile
- tablet
- desktop

### REGISTER
- mobile
- tablet
- desktop

### LOGIN
- mobile
- tablet
- desktop

### DASHBOARD
- mobile
- tablet
- desktop

### INDIVIDUAL COURSE
- mobile
- tablet
- desktop

### FEATURES
- Existing features
- Features left to implement
-------------------------

## Technologies Used:
- [Django](https://www.djangoproject.com/)
- [Python](https://www.python.org/)
- [JS](https://www.javascript.com/)
- [Bootstrap](https://getbootstrap.com/)

-------------------------
# Testing:
### Admin Section:
#### User Account Creation

|Scenario|Results|
|---|----|
|Verify successful superadmin access|Passed|
|Create a new user with staff status = true and verify that this user can act as an admin|Passed|
|Add a standard user. complete username, password and confirm password and create a new user|Passed|

#### Teachers
|Scenario|Results|
|---|----|
|Add a new teacher. Complete teachers name, upload teacher picture, add a description, email and phone. Verify that all fields are mandatory. Verify that a new teacher is created|Passed|
|Teacher deletion. Create a new teacher and create a new course for the same teacher. Delete the teacher. Verify that the course associated to the teacher is also deleted|Passed|
|Teacher Update. Verify that the teacher details can be updated|Passed|

#### Courses
|Scenario|Results|
|---|----|
|Add a new course. Verify that the following fields are mandatory: Teacher, Title, Lessons, Description, Price, Start date, Main pic, Is published|Passed|
|Add a new course. Verify that the following fields are optional:
Pic 1, Pic 2, Pic 3.|Passed|

#### Contacts:
|Scenario|Results|
|---|----|
|Add a new contact. Complete all mandatory fields and add a new contact.|Passed|
|Verify that when a registered user makes an inquiry for a course then a new contact is created.|Passed|
|Verify that when an unregistered user makes an inquiry for a course then a new contact is created.|Passed|

#### Front End Testings:
|Scenario|Results|
|---|----|
|Verify that for new users home page will display the following links: HOME, ALL COURSES, ABOUT, REGISTER AND LOGIN.|Passed|
|Verify that logo is displayed in all pages and screen sizes.|Passed|
|Verify that a services banner is displayed above the footer.|Passed|
|Verify that the footer is displayed in all pages.|Passed|
|Home page will displayed a max of 3 courses ordered by starting date.|Passed|
|Verify that clicking More info for a given course brings the user to that course's page.|Passed|
|In the course details page verify that the price and number of lessons are being displayed.|Passed|
|In the course details page verify that the teacher name and contact option are being displayed.|Passed|
|Verify that clicking the contact us button will open a modal window where the user can complete and submit a form.|Passed|
|For unregistered users verify that the modal window will auto populate the course name.|Passed|
|For registered users verify that the modal window will auto populate the course name, username and user email.|Passed|
|Verify that a registered user can only submit 1 inquiry per course, else a validation will be displayed.|Passed|
|When clicking enroll now the user will be redirected to stripe to complete the checkout.|Passed|
|Verify that the title, description and price is displayed correctly for each checkout.|Passed|
|Successful checkout. Card 4242 4242 4242 4242. 11/23. 100. Any name. Any post code. Verify that the user is redirected to the dashboard and the new course is displayed under "your courses".|Passed|
|Successful checkout with 3d secure 2 authentication. Card 4000 0000 0000 3220 >> 3D Secure 2 authentication must be completed for a successful payment. Verify that the user is redirected to the dashboard and the new course is displayed under "your courses".|Passed|
|Declined checkout. Card 4000 0000 0000 9995 >> Always fails with a decline code of insufficient_funds.|Passed|
|Register a new user and verify that the they are redirected to the home page.|Passed|
|Verify that validations are displayed during registration for all fields.|Passed|
|Verify that that validations are displayed during login for invalid credentials.|Passed|
|Verify that the home page for a logged user will display their Dashboard page and logout links.|Passed|
|Verify that the dashboard page will display all inquiries and bought courses for that user.|Passed|
|The about page will display 3 brief sections: About, our story and teachers. Verify that all teachers are displayed here dynamically.|Passed|
|Verify that the All courses page will display cards with all available courses. |Passed|
|Verify that a max of 6 courses per page are displayed and that if there is more courses pagination will be implemented.|Passed|


-------------------------

# Deployment

## HEROKU
//TODO >> THIS IS JUST A GUIDELINE
#### App deployment to Heroku
- Create a `requirements.txt` file using the terminal command ``pip freeze > requirements.txt``.
- Create a Procfile with the terminal command ``echo web: python app.py > Procfile``
- `git add` and `git commit` the new requirements and `Procfile` and then `git push` the project to Github.
- Create a new app on the Heroku website by clicking the "New" button in the dashboard. Give it a name and set the region to Europe.
- From the Heroku dashboard of your newly created application, click on "Deploy" > "Deployment method" and select Github.
- Confirm the linking of the Heroku app to the correct Github repository.
- In the Heroku dashboard for the application, click on "Settings" > "Reveal Config Vars".
- Set the following config vars and save all changes:
- Config Vars
Key	Value	Comments
//TODO
- The website should be live and a url will be provided to access it.
- https://yoga-app-django-m4.herokuapp.com/


## LOCAL
#### Local Deployment using Git
#### Steps on Github:
- Go to https://github.com/zippote/yoga-app
- Click Code
- Select HTTPS and copy the following url https://github.com/zippote/yoga-app.git

#### Steps on your local:
- Create a destination folder in your local >> ie: myFolderExample in the C drive
- Open the cmd and move to that folder >> cd C:\myFolderExample
- Type the following command: git clone https://github.com/zippote/yoga-app.git
- Hit enter and wait until the process is completed
- Open the project using your favourite IDE

-------------------------

### CREDITS
- Bootstrap template: 

-------------------------
### MEDIA
- Images from unsplash.com
