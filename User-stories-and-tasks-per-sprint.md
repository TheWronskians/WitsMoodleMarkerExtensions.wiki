# This page documents the user stories and associated tasks for each sprint 
### Sprint 1:
 1) As a developer, I want to setup a development environment and create user accounts that can be used for testing (**8 points**)  
a. Moodle marker installation  
b. Moodle installation  
c. Create user accounts for actors  
d. Assign user accounts  
e. Create an assignment  
f. Create a course  
g. Moodle introduction meeting  
h. Be able to enrol a user into a course  
i. Add a marker to an assignment  
j. Version control  
k. Travis CI and coveralls setup and integration with Github

### Sprint 2:
1. As a student I want to be able to see the status of my Moodle submission after I submit it to the marker because I want to see the progress of the marking process.(**8 points**)  
   a) Create ajax.php to implement ajax functionality      
   b) Create loadajax file to execute ajax.php script  
   c) Update locallib so file calls ajax.php  
   d) Check server functionality  
   e) After ajax script runs, check database to ensure continued functionality    
   f) Create the test files to reflect all possible outcomes: correct, incorrect and presentation error  
   g) Add a unit test  
   h) State diagram  
   i) Class diagram  
   j) Deployment diagram  
   k) Activity diagram  
   l) Component diagram  
   m) Use case diagram  
2. As a student, I want to be able to view my position in the marking queue because I want to estimate how long I have to wait before I receive the result of my submission. (**8 points**)  
   a) Order submissions in queue by date modified  
   b) Artificial queue for testing purposes to show movement of submissions in the queue  
   c) Test whether correct queue position is outputted  
   d) Update architecture to reflect queue querying   
   e) Create about 7 more users to see the queue position change   
   f) Check database functionality  
   g) Check server functionality  
   h) If we run into the case where marking happens to quick we want to make the marker sleep for 5 seconds so that we can see the the current users queue position change.  
   i) Update wiki  
3. As a student, I want to see if my submission contains a compile error and if so I want to view the error in its entirety because I would like some guidance on how to fix the error.(**5 points**)  
   a) Add button next to each test case to open new window with desired output  
   b) Check whether user has teacher or student privileges to determine the type of output  
   c) Check whether test case status is compile error to determine output  
   d) We want to add functionality to the view_page function which has an additional check to see load "details" page which will have the compile error output displayed.  
   e) We want to edited locallib.php and add a new public function called getDetails -> which will be used to direct the user to the compile error output page, this will work hand in hand with view_page function.  
   f) We want to query the database, making sure we have the right privileges and display the compile error output to the student.  
   g) Create test submission that gives a compile error when marked. To be used for testing    
   h) Check database functionality  
   i) Check server functionality  
   j) Test whether output is correct based on the user's permissions  
   k) Update architecture views to reflect compile error output  
### Sprint 3:
1. As a lecturer, I would like to go to a specific submission and view the submission output, the model output and the error output so I can manually view submissions and deal with student queries.(**5 points**)  
   a) Check permissions  
   b) Check server functionality  
   c) Check database functionality  
   d) Add a unit test  
   e) Query for the compile error  
   f) Access data from query  
   g) Display data on web page  
   h) Update use case diagram  
2. As a user I want to be able to see my position in the queue out of the total size. So that I am aware of where my submission will be if I resubmit. (**5 points**)  
   a) Check server functionality  
   b) Check database functionality  
   c) Query for the total queue size  
   d) Access the data from the query  
   e) Display the data to user  
   f) Sequence diagram  
3. As a lecturer, I want multiple matlab markers to be available for my matlab assignment in order to speed up the marking process.(**8 points**)  
   a) Install Matlab on server  
   b) Create Matlab assignment  
   c) Create test cases for assignment  
   d) Create test Matlab submission  
   e) Check server functionality  
   f) Check database functionality  
   g) Update architecture  
### Sprint 4:  
1. As a student I want to be able to submit a matlab script and have it marked regardless of whether or not there is an END at the end of the file in order to prevent the marker crashing due to this common issue(**5 points**)  
    a) Check functionality of matlabd    
    b) Check server functionality  
    c) Check database functionality  
    d) Change apache folder to remove temp  
    e) Add executable permissions  
    f) Write checkEnd bash script     
    g) Unit test  
    h) Update architecture  
2. As a lecturer, I want to be able to submit a matlab testing script which does not add an END to the function, so that if I forget to do so the marker will still function normally.(**5 points**)  
    a) Check database functionality     
    b) Check server functionality    
    c) Change input.m    
    d) Edit assignment test case    
    e) Check that input.m is changed on the server    
    f) Update architecture   
### Sprint 5:      
1. As a student, I want to be able to see the error output from my matlab submission in order to debug my matlab code more efficiently. (**10 points**)      
    a) Check database functionality   
    b) Check server functionality  
    c) Update use case diagram  
    d) Redirect error  
    e) Get error  
    f) Display on webpage  
    g) Unit test  
2. As a lecturer, I want to view the error from any matlab submission in order to deal with student queries more efficiently.(**10 points**)  
    a) Check database functionality     
    b) Check server functionality  
    c) Check permissions  
    d) Redirect error  
    e) Get error  
    f) Display on webpage  
    g) Unit test  
3. As a user, I want to see the output of my submission in a table format when I click on the information button, so that I can more easily see the information being displayed.(**3 points**)  
    a) Add table    

        
       
    