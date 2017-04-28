# Beta features not yet in MVP

## Custom Survey Generation

Allows user to create and automatically email custom survey to students

### How to use feature

1. As of now the email in which the automatic email sends from is hard 
coded. To send from your email go to ``./server/GroupController.js and replace 'test@gmail.com' and 'test' with your own email and password. 
2. restart server to update.
3. Go to ``localhost:3000/welcome```
3. Click on 'Generate'
4. A preview of a survey will appear
5. Scroll to the bottom to make edits
6. If no json file of users has been upload click the upload button.
7. An already made file can be found at the top of the directory 'students.json'. You can replace some of the data in the file with your own if you want to sent the email to your own address
8. After this has uploaded you can to choose it from a drop down by its ID
9. In order to create custom questions hover over the green plus. 
10. A popup will appear which will allow you to input a custom question
11. Click the generate button to generate the survey link and email the list of students that you uploaded.
12. you can copy and past the link and see that a custom survey has been generated. 
13. If you go to **localhost:3000/api/groups** and **localhost:3000/api/groups** you can see the results of what you just did. 
14. You can also click Dashboard and see the group and survey you generated. The group link does not currently function.

## Screen Shots

<img width="958" alt="welcome" src="https://cloud.githubusercontent.com/assets/15317353/25510388/92101ec0-2b74-11e7-92b1-02f0ae396a77.PNG">

<img width="960" alt="welcome_survey" src="https://cloud.githubusercontent.com/assets/15317353/25510411/bb6ea70a-2b74-11e7-9312-e0e14e71e63c.PNG">

<img width="960" alt="welcome2" src="https://cloud.githubusercontent.com/assets/15317353/25510416/c9029c32-2b74-11e7-952c-13c5a4179dfe.PNG">

<img width="960" alt="email" src="https://cloud.githubusercontent.com/assets/15317353/25510452/0607f136-2b75-11e7-8c2d-952850f9bb02.PNG">


