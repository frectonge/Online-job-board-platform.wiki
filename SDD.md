# 1. Introduction

## 1.1 Purpose:
* Letting people sign in to look for jobs or post job listings.
* Helping job seekers search for jobs and make resumes.
* Making it easy to keep track of job applications and manage them.
* Allowing employers to post job openings, see who's applied, and talk to applicants.
* Overall, the purpose of the Online Job Seeker Software is to make job hunting and hiring simpler for everyone involved.

## 1.2 Scope: 

* User Access:
Let users log in based on whether they're looking for a job or hiring.

* Job Search:
Help job seekers find jobs by location, title, and keywords.

* Application Tracking:
Allow job seekers to track their job applications and employers to manage applicants.

* Job Listing Management:
Let employers update job listings, add details, and set deadlines.

* Communication:
Facilitate communication between job seekers and employers about job opportunities.


# 2. System Architecture 



## 2.1 Overview 

 ### components : 
1. Frontend Client:
 >* This component represents the user interface of our platform, including web pages, forms, and interactive elements.

2. Backend Server:
 >* The backend server component handles the core logic of our platform, including user authentication, job listing management, and communication with the database.

3. Database:
 >* The database component stores all the data related to users, job listings, applications, and other relevant information.

4. External APIs:
> * Our platform interacts with various external APIs for additional functionalities such as authentication, location services, and third-party integrations.

5. Notification Service:
> * This component manages notifications to users, including email alerts, application status updates, and reminders.

6. Admin Panel:
 >* The admin panel component provides an interface for administrators to manage user accounts, review job applications, and moderate job postings.

***

![component Diagram drawio](https://github.com/frectonge/Online-job-board-platform/assets/163130844/d5800a73-0d51-4308-9052-d91a3c6d2c03)

***

## 2.2 Component 


![Class Diagram drawio](https://github.com/frectonge/Online-job-board-platform/assets/163130844/ea9befa6-db1c-47a6-9fcb-4a5b92074b76)



## 2.3 interactions


![Sequence Diagram drawio](https://github.com/frectonge/Online-job-board-platform/assets/163130844/bde5f71b-75ed-4096-bfdc-43b23fb15de4)



# 3. design patterns and principles 


***

## 3.1 design patterns :- 

A. Factory Method Pattern:
* We could use the Factory Method pattern to create different types of users (e.g., Job Seekers, Recruiters) based on user input during the registration process.

B. Observer Pattern : 
* We could use the Observer pattern to notify users when new job listings matching their preferences are posted or when the status of their job applications changes.

C. Strategy Pattern :
* We  could use the Strategy pattern to implement different algorithms for searching job listings based on criteria such as keywords, location, or industry.

## 3.2 principles :- 
### 1. SOLID Principles:

> * Single Responsibility Principle (SRP): Each class should have only one reason to change, meaning it should have only one responsibility.


> * Open/Closed Principle (OCP): Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This allows for adding new functionality without modifying existing code.


> * Liskov Substitution Principle (LSP): Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program.


> * Interface Segregation Principle (ISP): Clients should not be forced to depend on interfaces they do not use. This principle encourages the creation of smaller, more focused interfaces.


> * Dependency Inversion Principle (DIP): High-level modules should not depend on low-level modules. Both should depend on abstractions. Additionally, abstractions should not depend on details; details should depend on abstractions.

### 2. DRY (Don't Repeat Yourself):

>* The DRY principle states that every piece of knowledge must have a single, unambiguous, authoritative representation within a system. Duplication of code should be avoided by using abstraction, modularization, and code reuse techniques. This helps in reducing maintenance overhead and ensures consistency across the codebase.

## 4. Data design 

### 4.1 Database Schema 

![database Diagram drawio](https://github.com/frectonge/Online-job-board-platform/assets/163130844/037e769b-256a-448e-8289-19faa545f0ed)


# 5. UI design 

## 5.1 wireframe 
![wireframe ](https://github.com/frectonge/Online-job-board-platform/assets/163130844/f65f3455-10a3-41ef-826b-64c71e6a5a1f)

## 5.2 navigation 

## 5.3 UI 

![sign in-sign up ](https://github.com/frectonge/Online-job-board-platform/assets/163130844/de6fdc4b-c838-4eba-874c-7126b7350b74)
![home-job des](https://github.com/frectonge/Online-job-board-platform/assets/163130844/10df2783-e15b-4748-a423-1a81bf16170d)
![search](https://github.com/frectonge/Online-job-board-platform/assets/163130844/512ed501-7c32-4f00-aff8-f48b1b9dea7c)
![post-job](https://github.com/frectonge/Online-job-board-platform/assets/163130844/a90862bb-7256-4913-8720-d29ee2845997)
![profile ](https://github.com/frectonge/Online-job-board-platform/assets/163130844/e9fa8116-2ebc-4cdd-8ca6-4001d7e82294)


# 6. Dependencies
## Software Dependencies:- 

*  Web Server: Apache .
* Database: MySQL.
* Backend Framework: Node.js .
* Frontend Framework: React.
* Authentication: OAuth .
* Version Control: Git.
* CI/CD Tools: GitHub Actions .
* Testing Frameworks: JUnit .


##  Hardware Dependencies :- 

* Development Machines: Computers for developers with adequate specifications.
* Server Infrastructure: Cloud hosting on AWS.


## Network Dependencies
* Internet Connectivity: Stable internet connection.
* DNS Service: Domain name management.

