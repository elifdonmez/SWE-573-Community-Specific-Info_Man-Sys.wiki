# Software Requirements Specification
## Introduction
### Purpose
This document describes the software requirements for the community-specific information management system. The community-specific information management system is a web applications that have different communities. Users can create the content of communities to share information or organize an event by themselves and in this way, people who share the same interests can communicate with each other. 

### Scope
The project aims to build a web platform where people can communicate through routine updates or live engagements in a respectful way. Users can share text-based content or media like videos, gifs, or photographs. There are three different user roles; creator, moderator, and user. Those roles will be defined in the [definitions section](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/wiki/SRS#definitions).

### Definitions
**Community:** A group of people that share the same interest <br> 
**Content:** Text-based or media type contribution <br>
**Creator:** Admin of a community. It can be the initial creator of the community or another assigned person by the first onr. <br>
**Moderator:** A user assigned by the creator and responsible for the content in a community. <br>
**User:** A user that uses the platform. <br>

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
A registered user can sign in to the platform. The platform displays the suggested people, suggested communities, activities of the following people, and the enrolled communities on the main page after the login. <br>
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
**User Privacy:** The user data must be protected securely. <br>
**Content Protection for Private Communities:** Content in the private communities must be only available by the community members. 
### Assumptions & Dependencies
* The system is in line with the Personal Data Protection Authority laws.
* Moderators and creators monitor communities actively and efficiently. 
## Functional Requirements
### 1. User Registration:

**Description:** Users should be able to sign up for the system. <br>
**Requirement:** The new user shall sign up with a valid email address and password. <br>
**Requirement:** The new user shall see and accept KVKK rules. <br>
**Requirement:** The new user shall see an invalid credentials message if he/she attempts to sign up with invalid credentials. <br>


### 2. User Login:

**Description:** Registered users must be able to log in to the system. <br>
**Requirement:** The user shall log in with a valid email address and password. <br>
**Requirement:** The user shall see an invalid credentials message if he/she attempts to log in with invalid credentials. <br>

### 3. Main Page:

**Description:** Registered users must be able to see the activities of communities and following users on the main page. <br>
**Requirement:** The user shall see activities of enrolled communities. <br>
**Requirement:** The user shall see the activities of the following users. <br>
**Requirement:** The user shall search for other users by their name. <br>
**Requirement:** The user shall search for other users by advanced search methods. <br>
**Requirement:** The user shall search for communities by their name. <br>
**Requirement:** The user shall search for communities by advanced search methods. <br>

### 4. Content Creation:

**Description:** Users should be able to create text-based or media-type content within enrolled communities. <br>
**Requirement:** A user shall share text-based content when he/she is enrolled in a community. <br>
**Requirement:** A user shall share video-based content when he/she is enrolled in a community. <br>
**Requirement:** A user shall share image-based content when he/she is enrolled in a community. <br>

### 5. Content Management:

**Description:** Users must have the ability to manage their content. <br>
**Requirement:** The user shall see the content of a community when he/she enrolls in it. <br>
**Requirement:** The user shall vote a content in a community when he/she enrolls in it. <br>
**Requirement:** The user shall react to content with emojis in a community when he/she enrolls in it. <br>

### 6. Community Creation:

**Description:** Users should be able to create new communities with custom rules. <br>
**Requirement:** A user shall create a community. <br>
**Requirement:** A community creator shall create custom community rules. <br>

### 7. Community Management:

**Description:** Each community should have a creator, and that role should be manageable. <br>
**Requirement:** The community creator shall delegate the creator role to another user. <br>
**Requirement:** The community creator shall select moderators. <br>
**Requirement:** The community creator and moderators shall report appropriate content. <br>
**Acceptance Criteria:** The community creator can successfully delegate roles and assign moderators.

### 8. Following People:

**Description:** Users should be able to follow other users on the platform. <br>
**Requirement:** The user shall follow other users. <br>
**Requirement:** The user shall see the activities of other followed users. <br>


### 9. Enrollment in Communities:

**Description:** Users must be able to enroll in public communities.<br>
**Requirement:** A user shall enroll in a public community. <br>
**Requirement:** A user shall see the custom rules of a community. <br>
**Requirement:** A user shall see activities when he/she is enrolled in a community. <br>
**Requirement:** A user shall quit a community. <br>
**Requirement:** A user shall vote for content in an enrolled community. <br>

### 10. Private Communities:

**Description:** Users should be able to create private communities.<br>
**Requirement:** The user shall create private communities. <br>
**Requirement:** The creator of a private community shall invite other users to private communities. <br>
**Requirement:** A user shall receive an invitation when he/she is invited into a private community. <br>
**Requirement:** A user shall have access to the private community when he/she accepts the private community invitation. <br>
**Requirement:** A user shall reject a private community invitation. <br>
**Requirement:** A private community shall be visible to only participated or invited users. <br>

### 11. Suggestions:

**Description:** The system should suggest similar and popular communities and people.<br>
**Requirement:** The system shall provide suggested people based on user participation.<br>
**Requirement:** The system shall provide suggested communities based on user participation.<br>

## Attributes
* The system must ensure the secure storage and protection of user data, following Personal Data Protection Authority laws.
* Content within private communities must only be accessible to community members, ensuring strict privacy measures.
* The system must comply with relevant data protection laws and regulations.
* Active and efficient monitoring tools must be in place for both community moderators and creators to ensure content adherence to community rules.
* The system should be compatible with common web browsers to ensure accessibility across various platforms.

## References
> IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984 , vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205. keywords: {Software engineering;System analysis and design;software;requirements;specifications},