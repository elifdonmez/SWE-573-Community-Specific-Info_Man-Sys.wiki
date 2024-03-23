# Software Requirements Specification
## Introduction
### Purpose
This document describes the software requirements for the community-specific information management system. The community-specific information management system is a web application that has different communities. Users can create the content in certain templates of communities to share information or organize an event by themselves and in this way, people who share the same interests can communicate with each other. 

### Scope
The project aims to build a web platform where people can communicate through routine updates or live engagements in a respectful way. Users can share text-based content or media like videos, gifs, or photographs. There are three different user roles; creator, moderator, and user. Those roles will be defined in the [definitions section](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/wiki/SRS#definitions).

### Definitions
**Community:** A group of people that share the same interest <br> 
**Content:** Text-based or media type contribution <br>
**Creator:** Admin of a community. It can be the initial creator of the community or another assigned person by the first one. <br>
**Moderator:** A user assigned by the creator and responsible for the content in a community. <br>
**User:** A user that uses the platform. <br>
**Template:** A certain form of a post. It might contain mandatory and/or non-mandatory fields. <br>
**Profile:** Users can create a page for represents their information. <br>
**Standard Search:** Keyword-based search among communities or users. <br>
**Advanced Search:** Based on the template search. For example, to search posts in a specific community that has an image field. <br>
**Template:** A frame that is defined by the community creator to provide a structure to community members for creating posts. <br>

### Document Overview

* The General Descriptions section describes the system-to-be's general perspective with its functions and system constraints. Assumptions while designing requirements and system dependencies are defined here. 
* The Functional Requirements section contains design-relevant requirements based on system features.
* The attributes section defines the quality requirements.
* References can be found in the last chapter.

## General Descriptions
The system-to-be is a web application where any user after signing up can create a new community, explore them, or join into existing ones. Community creators are responsible for managing the shared content in that community by reviewing user inputs and defining post structures or defining rules, as default. Creators can delegate that task to another user or can carry out that management with moderators that he/she chooses.  <br>

Communities can be public or private depending on the creator of the community's choice. <br> 

A registered user can create, visit or join communities or follow other people on the platform. <br>

Any user, after signing in, sees the new updates in the communities he/she participated on the main page. Besides tracking the updates in the enrolled communities, the platform suggests similar communities based on the current ones. The platform also suggests similar people who share the same interests based on their community participation.

### Product Perspective
After the user signs up to the platform he/she can see the public communities on the main page that he/she can join.
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/bf2d2f08-850f-49b9-b094-c34ac8a2b8a8)
A registered user can sign in to the platform. The platform displays the suggested people, suggested communities, activities of the following people, and the enrolled communities on the main page after the login. <br>
The user creates content in the communities he/she enrolled in or votes for the content shared by other users in those communities. <br>
The user can create a new community. He/she can carry out the creator role by himself/herself in that community or he/she can assign a new creator and moderators. 
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/45968c26-7ace-4009-aa7a-0caf2adde2bc)
A signed-in user can see profiles of their own, or other users. They can search for communities and posts, visit communities or left comments to posts in the communities they participated. 
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/bbc6595a-aa1d-48a7-ae4d-658a77962a12)
A user can create a private community and invite other users. A user can join a private community only via an invitation.
![image](https://github.com/elifdonmez/SWE-573-Community-Specific-Info_Man-Sys/assets/16427033/60df7e47-8777-4f71-a48f-ebab09b6f72c)
### Product Functions
* **Sign Up:** The user signs up with a valid email address and password.
* **Login:** User login to the platform with the signed-up email address and password.
* **Template creation:** The creator of the community can define one or multiple templates that can be used to share information in that community.
* **Content creation:** The user can create text-based or media-type content in an enrolled platform if it is allowed in a template in that community. 
* **Content management:** The user can see and vote for other users' content or delete his/her content.
* **Community creation:** The user can create a new public community with custom rules. 
* **Community management:** Each community has a creator. That role can be delegated to another user. The creator can select other users as moderators.
* **Following people:** Users can follow other users.
* **Enrollment in communities:** Users can enroll in public communities.
* **Private communities:** Users can create private communities and send invitations to other users.
* **Suggestions:** The platform suggests similar and popular communities and people based on the enrolled communities of the user. 
* **Commenting on posts:** The community members can add comments under posts.
* **Visiting communities:** A user can visit a community and see posts and comments without joining into it.
* **Standard Search:** A user can search other users, posts, and communities with keywords.
* **Advanced Search:** A user can search posts that have specific template fields. 
* **Profile Management:** A user can create a profile by providing personal information like, a username, short bio, photograph, and title(profession).

### Constraints
**User Privacy:** The user data must be protected securely. <br>
**Content Protection for Private Communities:** Content in the private communities must be only available for the community members. <br>
**Community Protection:** A user cannot post into a community as a visitor. <br>
**Template Protection:** A user cannot post into a community without filling in mandatory fields in the selected post template.  <br>

### Assumptions & Dependencies
* The system is in line with the Personal Data Protection Authority laws.
* Moderators and creators monitor communities actively and efficiently. 

## Functional Requirements
### 1. User Registration:

**Description:** Users should be able to sign up for the system. <br>
#### High-Level Requirements
**1.1. Requirement:** The unregistered user shall sign up with a valid email address and password. <br>
**1.2. Requirement:** The new user shall see and accept KVKK rules. <br>
**1.3. Requirement:** The new user shall see an invalid credentials message if he/she attempts to sign up with invalid credentials. <br>
#### Detailed Requirements of User Registration (UR)
- **UR.1.** When an unregistered user navigates to the application URL the system shall display the login page. 
- **UR.2.** When an unsigned user navigates to the login page the page shall display the sign up button. 
- **UR.3.** When a user clicks on the "Sign Up" button the system shall navigate to the sign-up page.
- **UR.4.** When a user is on the sign-up page, they shall sign up by entering the username and password, checking the accept KVKK rules checkbox, and clicking on the sign-up button.
- **UR.5.** When a user is on the sign-up page, if they provide an existing email address the system shall display a warning message as "This email address is already registered."
- **UR.6.** When a user is on the sign-up page, if they do not provide an email address the system shall display a warning message as "The email address is missing."
- **UR.7.** When a user is on the sign-up page, if they do not provide a password the system shall display a warning message as "The password address is missing."
- **UR.8.** When a user is on the sign-up page, if they provide a non-English character in the email address the system shall display a warning message as "Invalid character."
- **UR.9.** When a user on the sign-up page, if they provide a non-English character in the password the system shall display a warning message as "Invalid character."
- **UR.10.** When a user is on the sign-up page, if they do not accept the KVKK rules by checking the accept KVKK rules checkbox the system shall display a warning message as "This email address is already registered."
- **UR.11.** When a user signs up successfully, the system shall navigate to the login screen.

### 2. User Login:

**Description:** Registered users must be able to log in to the system. <br>
#### High-Level Requirements
**2.1. Requirement:** The user shall log in with a valid email address and password. <br>
**2.2. Requirement:** The user shall see an invalid credentials message if he/she attempts to log in with invalid credentials. <br>
#### Detailed Requirements of User Login (UL)
- **UL.1.** When a user is on the login page, they shall sign in by entering the username and password and clicking on the sign-in button.
- **UL.2.** When a user is on the login page, if they provide an invalid email address the system shall display a warning message as "This email address is not registered."
- **UL.3.** When a user is on the login page, if they provide an invalid password the system shall display a warning message as "This password is not correct."
- **UL.4.** When a user is on the login page, if they do not provide an email address the system shall display a warning message as "The email address is missing."
- **UL.5.** When a user is on the login page, if they do not provide a password the system shall display a warning message as "The password address is missing."
- **UL.6.** When a user logs in successfully, the system shall navigate to the main screen.

### 3. Main Page:

**Description:** Registered users must be able to see the activities of communities and following users on the main page. <br>
#### High-Level Requirements
**3.1. Requirement:** The user shall see activities of all public communities. <br>
**3.2. Requirement:** The user shall see the activities of the following users. <br>
**3.3. Requirement:** The user shall search for other users by their name. <br>
**3.5. Requirement:** The user shall search for communities by their name. <br>
**3.6. Requirement:** The user shall search for posts by advanced search methods in communities. <br>
#### Detailed Requirements of Main Page (MP)
- **MP.1.** When the user is on the main page, they shall see posts of enrolled communities and followed users. 
- **MP.2.** The user search for a keyword by typing the keyword on the search box, and clicking on the search button. 
- **MP.3.** When the user searches for a keyword the system shall list all the posts and users (names) that have that keyword.  
- **MP.4.** The user shall extend the advanced search sidebar by clicking on the advanced search button.
- **MP.5.** While the users are on a community page they shall search for posts with specific template items by clicking on the advanced search button and selecting the template items that will be searched.
- **MP.6.** While the users are on a community page they shall search for posts with specific template items and keywords by clicking on the advanced search button selecting the template items that will be searched and typing the keywords for items.

### 4. Content Creation:

**Description:** Users should be able to create text-based or media-type content within enrolled communities. <br>
#### High-Level Requirements
**4.1. Requirement:** A user shall share text-based content when he/she is enrolled in a community that has a template that enables text-based content share. <br>
**4.2. Requirement:** A user shall share video-based content when he/she is enrolled in a community that has a template that enables video-based content share. <br>
**4.3. Requirement:** A user shall share audio-based content when he/she is enrolled in a community that has a template that enables audio-based content share. <br>
**4.4. Requirement:** A user shall share image-based content when he/she is enrolled in a community that has a template that enables image-based content share. <br>
**4.5. Requirement:** A user shall share geolocation when he/she is enrolled in a community that has a template that enables geolocation content share. <br>
**4.6. Requirement:** A user shall share date-time content when he/she is enrolled in a community that has a template that enables date-time-based content share. <br>
**4.7. Requirement:** If a user clicks on the share button without filling all the mandatory fields the system shall display an error message. <br>
#### Detailed Requirements for Content Creation (CC)
- **CC.1.** While there is a text input field the user shall enter a text in lower case.
- **CC.2.** While there is a text input field the user shall enter a text in upper case.,
- **CC.3.** While there is a text input field the user shall enter a text with upper case.
- **CC.4.** While there is a link input field the user shall enter a link input.
- **CC.5.** While there is a date-time input field the user shall enter a date-time input including year, month, day, hour, minute, second, and time zone.
- **CC.6.** While there is a video input field the user shall enter a video input by clicking on select video button and selecting video in MP4 format on the local computer.
- **CC.7.** While there is an audio input field the user shall enter an audio input by clicking on the select audio button and selecting audio in MP4 format on the local computer.
- **CC.8.** While there is an image input field the user shall enter an image input by clicking on the select image button and selecting the image in PNGi format on the local computer.
- **CC.9.** When the user fills in all the mandatory fields and clicks on the create post button, the system shall create a post on that community.
- **CC.10.** If the user does not fill in at least one mandatory field and clicks on the create post button, the system shall display an error message as "All mandatory fields must be filled."
- **CC.11.** The system shall display mandatory fields with red *.

### 5. Content Management:

**Description:** Users must have the ability to manage their content. <br>

#### High-Level Requirements
**5.1. Requirement:** The user shall see the content of a community when he/she enrolls in it. <br>
**5.2. Requirement:** The user shall vote for content in a community when he/she enrolls in it. <br>
**5.3. Requirement:** The user shall react to content with emojis in a community when he/she enrolls in it. <br>
**5.3. Requirement:** The enrolled user shall comment on posts in that community. <br>
#### Detailed Requirements for Content Management (CM)
- **CM.1.** While the users are on the community page, shall see posts in that community in ascending order by their creation and update date.
- **CM.2.** A user in a community shall click on the upvote button and increase the number of upvotes for that post.
- **CM.3.** A user in a community shall click on the downvote button and increase the number of downvotes for that post.
- **CM.4.** A user in a community shall click on the react button and select an emoji to create a reaction with that emoji or increase the number of emoji reactions with that emoji.
- **CM.5.** A user in a community shall enter a text consisting of English letters and numbers a comment to the comment fields and click on the comment button.
- **CM.6.** If a user does not enter a text into the comment section, the comment button shall remain unclickable and greyed out.
- **CM.7.** If a user enters a text that has anything else than English letters and numbers in the comment field, the comment button shall remain unclickable and greyed out.

### 6. Community Creation:

**Description:** Users should be able to create new communities with custom rules. <br>
#### High-Level Requirements
**6.1. Requirement:** A user shall create a community. <br>
**6.2. Requirement:** A community creator shall create custom community rules. <br>
**6.3. Requirement:** A community creator shall create post templates with mandatory and non-mandatory fields. <br>
#### Detailed Requirements of Community Creation (ComC)
- **ComC.1.** While the users are on the main page, they shall click on the create community button to create a community.
- **ComC.2.** While the users are on the Create Community page, they shall select the community privacy as private or public by using the privacy switch.
- **ComC.3.** While the users are on the Create Community page, they shall click on the add template button to add a template to that community.
- **ComC.4.** While the users are on the Create Community page, when they click on the add template button the system shall navigate to the create template page.
- **ComC.5.** While the users are on the Create Template page, they shall click on the add field button to add a field to that template.
- **ComC.6.** When on the add field section, The user shall select the field type from the dropdown menu.
- **ComC.7.** When on the add field section, The user shall check the mandatory checkbox to make that field mandatory.
- **ComC.8.** While the users are on the Create Template page, they shall click on the save button to save that template after they define at least one field.
- **ComC.9.** While the users are on the Create Template page, when they click on the save button the system shall navigate to the Create Community page.
-* *ComC.10.** While the users are on the Create Community page, they shall enter the community rules into the community rules text field by using English letters and numbers.
- **ComC.11.** While the users are on the Create Community page If they enter a text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out.
- **ComC.12.** While the users are on the Create Community page, they shall click on the save button to save that template after they define at least one template and community rules.
- **ComC.13.** While the users are on the Create Community page, when they click on the save button the system shall navigate to that community page.
- **ComC.14.** While the users are on the Create Community page If they do not define at least one template and community rules., the save button shall remain unclickable and greyed out.

### 7. Community Management:

**Description:** Each community should have a creator, and that role should be manageable. <br>
#### High-Level Requirements
**7.1. Requirement:** The community creator shall delegate the creator role to another user. <br>
**7.2. Requirement:** The community creator shall select moderators. <br>
**7.3. Requirement:** The community creator and moderators shall report appropriate content. <br>
#### Detailed Requirements of Community Management (ComM)
- **ComM.1.** When the community creators are on the community page, they shall click on the edit roles button to navigate to the edit roles page.
- **ComM.2.** When the community creators are on the edit roles, they shall select another user from the delegate creator dropdown and click on the delegate button to delegate the creator role to another user in that community. 
- **ComM.3.** When the community creators are on the edit roles, they shall select another user from the assign moderator dropdown and click on the assign button to assign a new moderator.
- **ComM.4.** While the community creators are on the edit roles page, they shall see the list of the current moderators.
- **ComM.5.** While the community creators are on the community page, they shall mark a post as inappropriate by clicking on the report button.
- **ComM.6.** While the community creators are on the community page, they shall mark a post comment as inappropriate by clicking on the report button.
- **ComM.7.** While the moderators are on the community page, they shall mark a post as inappropriate by clicking on the report button.
- **ComM.8.** While the moderators are on the community page, they shall mark a post comment as inappropriate by clicking on the report button.
- **ComM.9.** While community creators are on the community page when click on the reported content button, the system shall navigate to the reported content page and they shall see all the reported posts and comments.
- **ComM.10.** While community creators are on the reported content page, they shall delete reported content by clicking on the delete button on the contents.
 
### 8. Following People:

**Description:** Users should be able to follow other users on the platform. <br>
#### High-Level Requirements
**8.1. Requirement:** The user shall follow other users. <br>
**8.2. Requirement:** The user shall see the activities of other followed users. <br>
#### Detailed Requirements of Following People (FP)
- ** FP.1.** The user shall click on the username in a community post to navigate to a user profile.
- ** FP.1.** The user shall click on the username in a post comment to navigate to a user profile.
- ** FP.1.** The user shall click on the username in a search result to navigate to a user profile.
- ** FP.1.** When users are on another user's profile page they shall click on the follow button to follow those users.

### 9. Enrollment in Communities:

**Description:** Users must be able to enroll in public communities.<br>
#### High-Level Requirements
**9.1. Requirement:** A user shall enroll in a public community. <br>
**9.2. Requirement:** A user shall see the custom rules of a community. <br>
**9.3. Requirement:** A user shall see activities when he/she is enrolled in a community. <br>
**9.4. Requirement:** A user shall quit a community. <br>
#### Detailed Requirements of Enrollment in Communities (EC)
- **EC.1.** When users are on the search results page they shall navigate to a community page as a visitor by clicking on a community name and they see the posts, comments to the posts, reactions to the posts, community members, and community rules in that community. 
- **EC.2.** When users are on the community page, they shall see the community rules by clicking on the community rules button.
- **EC.3.** When users are on the community page, they shall quit the community rules by clicking on the quit community button.

### 10. Private Communities:

**Description:** Users should be able to create private communities.<br>
#### High-Level Requirements
**10.2. Requirement:** The creator of a private community shall invite other users to private communities. <br>
**10.3. Requirement:** A user shall receive an invitation when he/she is invited into a private community. <br>
**10.4. Requirement:** A user shall have access to the private community when he/she accepts the private community invitation. <br>
**10.5. Requirement:** A user shall reject a private community invitation. <br>
**10.6. Requirement:** A private community shall be visible to only participated or invited users. <br>
#### Detailed Requirements of Private Communities (PC)
- **PC.1.** While creators are on the private community page they shall select users to send invitations by clicking on the invite dropdown and typing at least 3 letters of a username. The dropdown field lists all possible users. 
- **PC.2.** When creators are on the private community page click on the invite dropdown and type at least 3 letters of a username the dropdown field shall list all possible users. 
- **PC.3.** When creators are on the private community page click on the invite dropdown and type at least 3 letters of a username and the dropdown field lists all possible users, they shall send an invitation to a user by selecting their name and clicking on the send invitation button.
- **PC.4.** When a user receives a private community invitation, the message button on the page header shall be highlighted with red. 
- **PC.5.** When users receive a private community invitation and click on the message button they shall accept the invitation by clicking on the accept button. 
- **PC.6.** When users receive a private community invitation and click on the message button they shall reject the invitation by clicking on the reject button. 

### 11. Suggestions:

**Description:** The system should suggest similar and popular communities and people.<br>
#### High-Level Requirements
**11.1. Requirement:** The system shall provide suggested people based on user participation.<br>
**11.2. Requirement:** The system shall provide suggested communities based on user participation.<br>
#### Detailed Requirements of Suggestions (PC)
- **PC.1.** When users are on the main page, the system shall display 5 suggested communities on the left side under the suggested communities header.
- **PC.2.** When users are on the main page, the system shall display 10 suggested people on the left side under the suggested people header.
- **PC.3.** When users are on the main page, they shall navigate to that community page by clicking on a community name in the suggested communities on the left side under the suggested communities header.
- **PC.4.** When users are on the main page, they shall navigate to that user profile page by clicking on a user name in the suggested users on the left side under the suggested users header.
- **PC.5.** The system shall list 5 suggested communities as 3 randomly selected communities in 10 most popular communities and 2 randomly selected 20 least popular communities.
- **PC.6.** The system shall list 10 suggested users as 7 randomly selected users in the 100 most popular people and 3 randomly selected users of 1000 least popular users.

### 12. User Profiles:

**Description:** The users can create public profile pages.<br>
#### High-Level Requirements
**12.1. Requirement:** The user shall create a profile by providing a bio, photo, and title.<br>
**12.2. Requirement:** The user shall edit a profile. <br>

#### Detailed Requirements of User Profiles (UP)
- **UP.1.** When users are on the main page, they shall navigate to the profile page by clicking on their user name on the right top.
- **UP.2.** When users are on the profile page, they shall define a short bio by using English letters and numbers.
- **UP.3.** When users are on the profile page, and define a bio, if they enter text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out and the frame of the bio field is highlighted with red.
- **UP.2.** When users are on the profile page, they shall define a title by using English letters and numbers.
- **UP.3.** When users are on the profile page, and define a title, if they enter text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out and the frame of the title field is highlighted with red.
- **UP.4.** When users are on the profile page, they shall upload a profile picture in PNG format from the local computer by clicking on the upload button and selecting an image. 
- **UP.5.** When users are on the profile page, they shall update their profile by changing their bio, title, and profile pictures and clicking on the save button.
- **UP.6.** When users are on the profile page, they shall save their profile by clicking on the save button.
- **UP.6.** When users click on the save button on the profile page, the profile is saved message is displayed.


## Attributes
* The system must ensure the secure storage and protection of user data, following Personal Data Protection Authority laws.
* Content within private communities must only be accessible to community members, ensuring strict privacy measures.
* The system must comply with relevant data protection laws and regulations.
* Active and efficient monitoring tools must be in place for both community moderators and creators to ensure content adherence to community rules.
* The system should be compatible with common web browsers to ensure accessibility across various platforms.

## References
> IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984, vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205. keywords: {Software engineering;System analysis and design;software;requirements;specifications},