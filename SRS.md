# Software Requirements Specification
## Introduction
### Purpose
This document describes the software requirements for the community-specific information management system. The community-specific information management system is a web applications that have different communities. Users can create the content of communities to share information or organize an event by themselves and in this way, people who share the same interests can communicate with each other. 

### Scope
The project aims to build a web platform where people can communicate through routine updates or live engagements in a respectful way. Users can share text-based content or media like videos, gifs, or photographs. There are three different user roles; creator, moderator, and user. Those roles will be defined in the [definitions section](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/wiki/SRS#definitions).

### Definitions
**Community:** 
**Content:** 
**Creator:** 
**Moderator:** 
**User:** 

### Document Overview

* The General Descriptions section describes the system-to-be's general perspective with its functions and system constraints. Assumptions while designing requirements and, system dependencies are defined here. 
* The Functional Requirements section contains design-relevant requirements based on system features.
* The attributes section defines the quality requirements.
* References can be found in the last chapter.

## General Descriptions
The system-to-be is a web application where any user after signing up can create a new community or join into existing ones. Community creators are responsible for managing the shared content in that community by reviewing user inputs or defining rules, as default. Creators can delegate that task to another user or can carry out that management with moderators that he/she chooses.  <br>

Communities can be public or private depending on the creator of the community's choice. <br> 

A registered user can create or join communities or follow other people on the platform. <br>

A user, after signing in, sees the new updates in the communities he/she participated on the main page. Besides tracking the updates in the enrolled communities, the platform suggests similar communities based on the current ones. The platform also suggests similar people who share the same interests based on their community participation.
### Product Perspective
After the user signs up to the platform he/she can see the public communities on the main page that he/she can join.
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/bf2d2f08-850f-49b9-b094-c34ac8a2b8a8)
A registered user can sign in to the platform. The platform displays the suggested people, suggested communities, activities of the following people, and on the enrolled communities on the main page after the login. <br>
The user creates content in the communities he/she enrolled in or votes for the content shared by other users in those communities. <br>
The user can create a new community. He/she can carry out the creator role by himself/herself in that community or he/she can assign a new creator and moderators. 
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/45968c26-7ace-4009-aa7a-0caf2adde2bc)
A user can create a private community and invite other users. A user can join a private community only via an invitation.
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/60df7e47-8777-4f71-a48f-ebab09b6f72c)
### Product Functions
* **Sign Up:** The user signs up with a valid email address and password.
* **Login:** User login to the platform with the signed-up email address and password.
* **Content creation:** The user can create text-based or media-type content in an enrolled platform. 
* **Content management:** The user can see and vote for other users' content or delete his/her content.
* **Community creation:** The user can create a new public community with custom rules. 
* **Community management:** Each community has a creator. That role can be delegated to another user. The creator can select other users as moderators.
* **Following people:** Users can follow other users.
* **Enrollment in communities:** Users can enroll in public communities.
* **Private communities:** Users can create private communities and send invitations to other users.
* **Suggestions:** The platform suggests similar and popular communities and people based on the enrolled communities of the user. 
### Constraints
### Assumptions & Dependencies
## Functional Requirements
## Attributes
## References
> IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984 , vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205. keywords: {Software engineering;System analysis and design;software;requirements;specifications},