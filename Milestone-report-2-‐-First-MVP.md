# Milestone Information
**Start Date:** 24.3.24 <br>
**End Date:** 24.3.24

_**Description:** First MVP with basic features; login, registration, user profile, public community creation with one default template that has a title and description only and, visit communities._

# Milestone Insight

In this milestone, the scope is to provide the basic functionality of the application. <br>
**Milestone link:** [First MVP](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/milestone/12?closed=1) <br>
**Application Link:** https://comm-image-5ptp2bxnra-oe.a.run.app/

# Installation
* Clone the repo 
* Install [Python3](https://www.python.org/downloads/)
* Run `pip install -r requirements.txt`
* Download [MySQL](https://dev.mysql.com/downloads/mysql/)
* Create the MySQL database locally with the creation script [here](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/wiki/Database-Creation-Script).

# Database Diagram
The database is built in MySQL database with MySQL Workbench. ER diagram is below.

![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/882428a7-192f-40f1-85df-391a5e530027)

# Achivements

## Investigation on Django and MySQL
- Check official Django documentation
- Investigate the integration of MySQL and Django
- Learn Django best practices

### Lessons Learned
- Django is a lightweight full-stack development framework that works with Python.
- MySQL Workbench is a tool easy to use application to create and interact with databases.

## Project Setup and Configuration
- Prepare development environment (IDE setup, MySQL workbench installation)
- Created Django project structure.
- Configured project settings.
- Integrated necessary Django apps for core functionality like Django authentication, and MySQL database integration.

### Lessons Learned
- PyCharm is selected as IDE, it is useful for creating virtual environments but it is not as lightweight as VS code. Besides git integration with VS code is way easier to use than PyCharm.
- Django project structure is based on the MVC design pattern. 
- Models are models and they represent database tables or in other words the data.
- Views represent the "control" part of the MVC pattern. The functionality of the page is implemented here. 
- Templates (HTML files) are the view part of the MVC pattern and they contain the implementation of the user interface.

## Database Design
- Designed MySQL database schema

### Lessons Learned
- Instead of creating the database design in advance, creating it on fly while developing the application gives more flexibility but this approach might be not applicable in larger projects.

## User Interface Development
- Created HTML templates using Django template language.
- Styled user interface using CSS.

### Lessons Learned
- Minimum amount of CSS is used since the limited time. 
- Putting logic on the HTML files is avoided as much as possible but still, there is logic in some pages. For that rework is required and that logic should be moved to views from the HTML files.

## User Authentication and Authorization
- Implemented user authentication using Django's built-in authentication system.

### Lessons Learned
- That built-in authentication system is very easy to use and apart from the Login page it enables to use logged in user data in other pages.

## Deployment Preparation
- Created Dockerfile and docker-compose.yml.
- Prepared requirements.txt file for Python dependencies.
- Explored deployment options using Google Cloud Platform.

### Lessons Learned
- That was the most challenging part of the project for me. I need to learn docker and cloud technologies in detail.

# Challenges
- **Understanding Django structure:** Initially, grasping the MVC (Model-View-Controller) structure of Django posed a learning curve. Understanding how models, views, and templates interacted within this framework required a concerted effort. This is resolved by reading the official Django documentation to gain a comprehensive understanding of its architecture and design patterns.
- **Avoiding logic in UI code (HTML):** Resisting the temptation to embed excessive logic directly into HTML templates was a challenge. Ensuring that HTML remained focused on presentation without crossing into the realm of business logic required disciplined coding practices.
- **Deployment:** Deploying the Django application using Docker and exploring Google Cloud deployment options posed significant challenges due to limited prior experience with these technologies.

# Conclusion
In this milestone, I embarked on developing the initial MVP of the project, focusing on essential functionalities such as user login, registration, profile management, community creation, and community visits. Meanwhile, I familiarized myself with Django and MySQL integration, adopting Django's best practices and gaining insights into efficient project setup and configuration. My understanding is deepened of Django's MVC pattern, where models represent data, views implement functionality, and templates define the user interface.

Designing the MySQL database schema on the fly during development provided flexibility, albeit with considerations for larger projects. Creating HTML templates with Django's template language and styling the user interface using CSS enriched my front-end development skills.

The most demanding aspect was deployment preparation, involving Dockerfile creation, dependencies management with requirements.txt, and exploring deployment options on the Google Cloud Platform and overcoming the deployment challenges required intensive self-study and experimentation.




