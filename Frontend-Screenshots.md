## Authentication

* One can create a new account or log into an existing account by using an email-password combination.
* Other than that, social media login using Google or GitHub is also possible.

![Login](https://user-images.githubusercontent.com/45410599/129162380-9c869ed3-2238-4af2-8cfb-abbc530e5491.png)

![Register](https://user-images.githubusercontent.com/45410599/129162412-0be430ff-aac4-41a6-9bef-5f5d7172d385.png)

## Project Management

* Once logged in, the user can create a project in which they can add other members and perform various activities such as -
    * Adding/editing/deleting images
    * Creating/editing/deleting labels
    * Creating and training models and much more...

![Project](https://user-images.githubusercontent.com/45410599/129163279-727cbd51-c4a0-4f25-b56e-f52a9bdabad0.png)

# Image Labelling

* After adding images and creating labels, once can label those images with the created labels.

![88231334-ad6ac000-cc91-11ea-997a-fdc5539a1dad](https://user-images.githubusercontent.com/45410599/129164236-d2fcd6eb-c1aa-4fb6-ba66-076bdb00c53d.png)

![88231351-b3f93780-cc91-11ea-98fb-161f8807b1ba](https://user-images.githubusercontent.com/45410599/129164264-82a4b9d4-031e-475d-9d46-65439bed26e8.png)

# Object Path Tracking

* As all images are geo-tagged, images with the same labels can be used to implement object path tracking and view the location path of an object.

![PathTracking](https://user-images.githubusercontent.com/45410599/129164000-f152ba43-4746-4c9d-86a0-cba69951353d.png)

## Team Management

* Each project can have multiple teams, each having a specific role. Team members can only perform actions in a project that their role specifies.
* E.g a member with `images` role can only add, remove or edit images.
* Other project members can also be made admins.
* Admins can perform various actions such as -
    * Add/remove project members
    * Create/delete/edit teams
    * Edit a project's details and much more...

![TeamDetails](https://user-images.githubusercontent.com/45410599/129161422-b2d1c577-c0f1-4a73-ace2-646b039d1ffc.png)

## Project Activity Tracking

* All activity and changes inside a project can viewed in the `Project Activity` section inside a project.
* All activity is present in form of a list of logs.
* These logs can be filtered to view `category-specific`, `team-specific` and `member-specific` logs.
* It is also possible to only view the activity on a single entity such as an image, label or mode. That is viewing `entity-specific` logs.

![Frontend Project Activity Tracking](https://user-images.githubusercontent.com/45410599/126866771-2584c384-142e-42ff-90f5-ba5f0f39ce0b.gif)

## Team-wise Chat System

* Each team has a chatroom where all the team members can converse about progress on the project.
* Web sockets are used here to maintain a live feed of messages.

![Chat System](https://user-images.githubusercontent.com/45410599/128378626-0f37d041-9e8f-4d88-84a3-8fc7686ffcf2.gif)

## Issue Tracking System

* Project members can create issues within a project. A list of all such issues can be viewed in the `Project Issues` section inside a project.
* An issue contains a title, a brief description and the category. It can optionally have a due date, priority, current status and can be associated with an entity (e.g. Image, Model, Label etc).
* Project admin can assign an issue to a particular project member and a team.
* Issues can be associated with activity logs to track and display its progress
* In `Project Issues` section, issues can filtered on the basis of `category`, `team` and asociated `entity`.
* Issue details of a particular issue can be viewed and edited. 
* To improve collaboration, each issue is associated with a comment section where the project members can discuss upon the issue.
* Associated activity of the issue can be viewed in the activity section besides comment section.

[![Issue Tracking System](https://user-images.githubusercontent.com/76858666/188283515-7caeabbe-ec05-40dd-83c3-cdee2d410c43.png)](https://user-images.githubusercontent.com/76858666/188283317-816e5904-0779-42f4-a002-024365044280.mp4)

## Notification and Emailing System

* User is notified in case of following events :
    * added to a project
    * added to team
    * assigned an issue
    * assigned issue is updated
    * someone comments on assigned issue
    * mentioned in team chat
* User will also receive email notifications regarding above activites 
![notification list](https://user-images.githubusercontent.com/76858666/189516880-63061896-b467-47ad-b26f-02a1b31b801b.gif)
![email-system](https://user-images.githubusercontent.com/76858666/189420123-57a46517-b488-4799-a4bb-bf51aada7972.png)

## Project Analytics

* Project Analytics can be viewed in the `Project Analytics` section inside a project.
* One can view the number of labels created every month and the label distribution.
* Detailed issue analytics are also provided. Composition of issues on the basis of category, status and priority can be viewed.

![analytics short](https://user-images.githubusercontent.com/76858666/189516990-fddaf9e2-011d-48d8-9b69-8efc5418d230.gif)
