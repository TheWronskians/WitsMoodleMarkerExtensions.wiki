## Sprint 1:  
Proof of meetings:  
### 1) Sprint planning meeting:  
 13th August 2018  
There are 2 parts to moodle,   
-	Moodle Plugin (The website)  
-	The plugin has recently been rewritten, by Richard, in PHP (most of the functionality is working)  
-	Moodle Marker  
-	The marker is the old one that has been used in the past. It is written in a combination of BASH and php.  
-	Address: marker.ms.wits.ac.za > /var/www/html/marker  

The process of communication between the plugin and the marker is now event based.   

NB: JSON string which is sent to the marker and JSON string which is received by the marker, done through a callback. Wronskian input on this process …  

Components  

Marker:   
-	There are multiple markers available on moodle, a marker is booked by a submission which has been in the queue the longest, sort the database by time modified. There is a timeout function to how long a submission can use a marker, usually a minute. Nothing should be running for longer than that.   
-	There is also a prod function available to the “lectures/person in charge”, to nudge the marker if the maker does not automatically pick up a submission.  
-	Students submission is base64 hash encryption.  
-	Students main file is always stored as <source>.<language>  
-	Students files are overwritten by lectures test files.  
-	According to the policy of not showing students the output, all test cases encoded have a “.yml” file associated with it which shows a certain message pertaining to the test case or cases which have failed.  
-	Richard’s “.yml” files take in args which is an optional command line parameter.  
-	All of the languages that the marker can support are in a file called “languages.json”, which contains various   functionality from unzipping files to compiling programs as well as the use of pipes (important concept).   
-	There are pipes to stdin, stderr, stdout   
-	One of the main problems is using matlab    

### 2)	 Daily SCRUM meetings: Refer to WhatsApp Sprint 1 chat.txt  
### 3)	 Backlog refinement meeting: Refer to Taiga timeline  
### 4)	 Sprint retrospective meeting:  
30th August 2018  
Sarah – Have the backlog refinement meeting as soon after the planning meeting as possible in order to start working on tasks sooner.   
Tasneem – Suggested a weekly working time in order to make collaboration easier.  
Zachary – Communication with Richard should be more seamless especially in trying to meet him.    
Rylan – Attempt to ask Richard as much as we can about specific things for the sprint to limit the amount of times we need to see him thereafter.  
Jia Hao – We need more understanding of how Moodle works.     
Tamlin – Everyone should manage what is assigned to them on Taiga themselves.  

# Sprint 2
Proof of meetings:  
### 1) Sprint planning meeting:  
	5th September 2018  
	Notes:  
•	Try to set up development environments on each members respective machines – necessary?  
•	PHP file that echos out the js that serves it  
•	Myfile.php?id=…  
•	Wrap function in a div  
•	/etc/hosts edit it to make moodle dev 1   
•	Unit test: What would database look like for a pending? Then call that specifically and see if it matches  


### 2) Backlog refinement meeting:  
	10th September 2018  
	Refer to Taiga task board  

### 3) Daily SCRUM meetings:  
	Refer to WhatsApp chat export  

### 4) Retrospective meeting:  
	20th September 2018  
	The team mutually decided that we need to manage our own taiga tasks. We decided to set up a standing meeting time every Tuesday as a working time.    

This sprint we had a much greater understanding of the Moodle API and of the scrum process in general. This allowed us to work effectively as a team and implement all the user stories assigned to this sprint.  

# Sprint 3  
Proof of meetings:  
### 1) Sprint planning meeting:  
	24th September 2018  
	Notes:  
•	Try to set up development environments on each members respective machines – necessary?  
•	Meet with Pravesh to get understanding of how Matlab works on worker  
•	Lecturer output to be completed  
•	Matlab – Fix issue of not ending functions  
•	Stderr redirect  
•	Incorporate matlab id in matlabd tester file and incorporate in pipe name  
•	Max 4 markers  
•	Install matlab - Shun  
### 2) Backlog refinement meeting:  
	2nd October 2018  
	Refer to Taiga task board  

### 3) Daily SCRUM meetings:  
	Refer to WhatsApp chat export  

### 4) Retrospective meeting:  
	11th October 2018  
	Make more immediate changes to architecture.    
	Need to have a bigger focus on unit testing  
# Sprint 4  
Meetings:  
### 1) Sprint planning meeting:  
	18th October 2018  
Notes:     
•	Testing functions that don’t have an end   
•	Show the error to lecturer  
•	Dealing with a missing end in the lecturer’s test  
•	Jailing files  
•	Research systems that do jailbreaking  
•	Stop writing to current directory  
•	Look into App Armour  
•	Chroot = block file systems, network, launch other matlab  
•	Language file: Mark comes from code  
•	Jupyter notebook grading  
•	Rather than marker returning mark  


### 2) Backlog refinement meeting:  
	19th October 2018  
	Refer to Taiga task board  

### 3) Daily SCRUM meetings:  
	Refer to WhatsApp chat export  

### 4) Retrospective meeting:  
	5th October 2018  
	Make more immediate changes to architecture.  

# Sprint 5  
Proof of meetings:  
### 1) Sprint planning meeeting:     
  8th November  
### 2) Backlog refinement meeting:  
  9th November  
### 3) Daily SCRUM meeting  
   Refer to whatsapp chat  
### 4) Retrospective meeting:  
  26th November  
  