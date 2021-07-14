# Software Requirements Specification <br/> for <br/> Attendance Tracker System



**Prepared by** <br/>
Md. Arfaqur Rahman - 1821621042 <br/>
Sami Sadi - 1721025042 <br/>
Mahin Mostafa - 1721471042 <br/>
Md Ataullah Al Mahmud - 1722086042 <br/><br/><br/>




**North South University**<br/>
**Software Engineering (CSE - 327)**<br/>
**10 July 2020**



# Revision History
| Revision | Date | Authors |
| :---         | :---       | :---   |
| 1.0 | 7.7.2021     | Md. Arfaqur Rahman    |
| 2.0     | 7.7.2021        | Sami Sadi       |
| 3.0    |   7.7.2021      | Mahin Mostafa      |
| 4.0     |  7.7.2021       | Md Ataullah Al Mahmud      |

# Chapter 1
## Introduction
In this ever-changing modern world, communication is the key to efficient workflow management and productivity improvement. In an office, the team-lead needs to keep track of his employees’ activities and give necessary directions whenever necessary. An attendance management tool can be very handy when it comes to maintaining which employee is free or which employee will be available after a few hours for performing an important bug fix. 

### 1.1 Purpose
The purpose is to create a platform for office employees and bosses to keep in constant contact with one another at any time. The team lead/ project manager can keep track of how far an employee is from an office and approximately how long it may take him/her to arrive for attending the next meeting. How many hours on average an employee has been working in a week, if he/she is putting in extra hours for the sake of meeting deadlines and whether or not an employee has been taking longer than usual time to do something simple are some of the ways team leaders can be benefitted from "Attendance Tracker System".

### 1.2 Intended Audience
* Developers
* Project Testers
* Marketing Department

### 1.3 Intended Use
* **Developers:** <br/>
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

* **Project Testers:** <br/>
Testers can use this SRS to test the software as per requirements. This will make the testing more organised as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

* **Marketing Department:** <br/>
Marketing department can use this SRS to get an idea about what they are going to promote and what
are the features of this project and how this features will help the clients or users.

### 1.4 Product Scope
Basically this web based application is for people who work in an office or a company. This is a completely new application that we will be built from scratch which will make it easy for employees to record their arrival time and take off time. <br/>

Benefits of this web application:
1.	Users can enter attendance.
2.	Users can let the boss know that he is available for the next assignment.
3.	Users can turn on GPS to let the boss know how far from the office he is.
4.	Users can check if team members are working enough hours per week on average.
5.	User can keep tabs on the productivity of his employees.
6.	Users can make conversation with team members and managers.
7.	Users can make sure that none of the employees are overworking or slacking off.
8.	Users can search for alternative if one project team is putting in too much work hours.
9.	Users can update the next assignment to be performed by an employee in real time.


Objective of our web application is to:
1.	Give bosses a better chance to evaluate their employees performance and dedication.
2.	Give employees a better chance to have good contact with peers and bosses.


Goals:
1.	Our goal is to ensure that, no communication gap is there between employees and bosses.
2.	We are providing online service so that user can communicate instantly.
3.	Users save their valuable time.


### 1.5 Risk Definition
1.	For unstable network connection, conversation between users can be disrupted.
2.	Too many server requests is not controllable for the server.
3.	Too much user at a same time can cause server traﬃc.



# Chapter 2
## Overall Description
We are going to build an android based application that will provide very useful medical services to the users who are basically job holders and office employees. It will be a common platform for senior project leads who will delegate the tasks and junior officers who will complete the tasks. This is completely a new product and we are going to build it from scratch.

### 2.1 User Classes and Characteristics
For a company that is driven to improve its productivity and employee's professional growth, this app can provide ample benefits.
*	user can be a senior project manager.
*	user can be any software engineer.
*	user can be a quality assurance engineer.
*	user can be a network admin.
*	user can be a trainee.


### 2.2 User Needs
Users will be using this application for communication and on check in and check out occasions. If project managers need to find who their most skilled employee is, they will be able to do so with ease by using our application. Also if some employee is not working as productively as he used to, they can take necessary steps to mitigate any problem said employee is facing. Employees will communicate with their colleagues and coworkers through the app. On the other hand, manages and team leads will assign certain tasks to individual employees with it.

### 2.3 Operating Environment
Operating environment for “Attendance Tracker System” is as listed below.
*	Operating system: Any kind of Android OS
*	Database: Firebase.
*	Platform: Java, Android Studio.


### 2.4 Constraints
*	We have to develop the application in Java language.
*	The developed system must work in the client’s operating environment, which is Android.
*	We have to finish the project within 2 months.


### 2.5 Assumptions
*	Users can read and write English.
*	Users have devices that support internet service.
*	Users have a stable internet connection .


# Chapter 3
## Requirements

### 3.1 Functional Requirements
1. **As a user** <br/>
**I want to** enter my arrival time and departure time <br/>
**so that,** I can let my boss know I am punctual and dependable. 
#### Confirmation
*	User has to enter the the coming and leaving time with a button tap. If he is late, a warning will be shown.
*	If the use is leaving early, a warning will be shown stating that he is leaving too early with a checklist of reasons (personal illness, medical appointment, out of office appointment) to state why he is leaving too early. 
*	If all is ok, he can leave and his departure time will be recorded into database with an email notification.

2.  **As a team lead** <br/>
**I want to** assign tasks <br/>
**so that,** I can run the current project smoothly. 
#### Confirmation
*	Team lead can view lists of employees who are currently free.
*	He can sort the list of free employees based on experience. He can now choose an employee whom he sees fit for completing the task. If it is a difficult task, he can choose an experienced employee and if it is an easy one, he can choose anybody.
*	Team lead has to put a date and time to fix the deadline.
*	Team lead and assigned Employee will get a notification as email and mobile text.
*	If the employee, who was assigned the task, needs more time than was initially assigned, he can chat with the team lead. The team lead can extend the deadline accordingly.
*	If the employee, who was assigned the task, has no issue with the deadline or any further questions, he will accept the task and team lead will receive email/ text notification that the task was accepted. If the task was not accepted by the employee for some reason, the team lead will look for another employee who is free and repeat the same procedure.

3. **As a quality assurance engineer** <br/>
**I want to** notify a team lead<br/>
**so that,** so that, he can fix some bugs that I recently found. 
#### Confirmation
*	QA engineer can  issue a flag for a bug fix and await for a team lead’s response. An email/text will be sent to the individual team lead.
*	QA engineer can chat with team lead and explain what bugs were encountered.
*	The flag will be removed when team lead accepts the bug fix request. The QA engineer will receive an email notifying himself that his bug fix request was accepted.
*	QA engineer may need to chat with junior developers/employees working under that certain team lead to discuss possible bug fixes.

4. **As a network administrator** <br/>
**I want to** notify all about internet unavailability/minor issues <br/>
**so that,** they can be aware of the problem beforehand and take certain measures.
#### Confirmation
* Useers Network admin can post a warning about imminent network troubles
* System admin will get an option to enter the probable time and date of current network issues.
* Network admin may post about firewall upgrade.
* Other users can comment on his posts asking how long things are going with a network issue.

5. **As a trainee/intern**<br/>
**I want to** to seek help from a senior <br/>
**so that,** I can get suggestions to solve a problem that I am facing. .
#### Confirmation
* Trainees can chat with a senior and ask for help.
* Trainees can ask the team lead for the next assignment.
* Trainees will receive ratings based on their performance.
* Trainees will get a notification pop up and receive an email any time someone assigns them a task or rates their work.

6. **As a product manager**<br/>
**I want to** be able to talk with the team leads <br/>
**so that,**  I can get an idea of how the current projects are 
#### Confirmation
* Product managers can chat with team leads.
* Product managers can post an issue to ask for all team leads opinion if they can start another new project.


### 3.2 Non Functional Requirements
**Performance Requirements:** <br/>
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**
* System will use secure database.
* Senior employees can assign tasks, junior employees cannot assign tasks or edit/modify given tasks. 

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users.
* Backup database should be used so that in events of data loss or hack, the system can fall back on it.

# Appendix A
## Glossary

**Firebase:** Firebase is a Backend-as-a-Service — BaaS — that started as a YC11 startup and grew up into a next-generation app-development platform on Google Cloud Platform. Firebase is a server, an API and a  datastore, all written so generically that a developer can modify it to suit most needs. <br/>

**OS:** Operating System <br/>

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. <br/>
