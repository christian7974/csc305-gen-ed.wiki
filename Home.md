# Welcome to the CoursiQuity Wiki! 
Here you can find useful information on how to modify our application (both the frontend and backend).

# Frontend
The frontend of our app was created using Thunkable's Drag and Drop UI. One thing that we tried to make sure of is that the UI is simple enough for people who are not comfortable with using applications to be able to use our app, which is why we utilized large buttons with an easy-to-read, sans serif font that makes our app look visually pleasing on every device. We also used a light colored background with dark text and buttons to have a very high contrast, making it easy to read for people who are visually impaired.  
Another aspect of our frontend that we focused on was the flow of our app. We wanted to minimize the amount of unnecessary clicks that a user may make (as that can confuse a user and decrease their experience) and to have our app flow between each screen. One way we went about this was showing the user the information about a class when they click on it before adding it to a list. The user is presented with the title, course code, description and the outcomes of a course when they click on it and on that screen, they can choose to add the course to the list or to exit without adding the course.

# Backend
Our backend for our application was implemented using Google Firebase, which is a tool created by Google that acts as a database as well as handles all of the functionality of our app (authentication, authorization of users, etc) as part of the system. The data of our users and 
the courses are stored in the Firebase Realtime Database (RTDB), a NoSQL database. The main roots of our RTDB include the:
- ```courses```, which is where the data for each course at URI is stored (this includes a course's description, the outcomes that that course fulfills as well as the title of the course). The courses are grouped by their program of study.
- ```outcomes```, which has every combination of every General Education outcomes stored. When people make a search for courses, the General Education Outcomes that they have fulfilled are used to lookup which outcomes they have left to fulfill.
    - Under the ```outcome_to_bit``` root, there is a General Education outcomes and a bitset that corresponds to each outcomes. For instance, A1 is 1, A2 is 2 and so on for every other outcomes. This allows us to easily combine outcomes (for instance, a course that fulfills A1 and A2 is 3, since A1 is 1 and A2 is 2). 
    - Under the ```bitset_to_outcomes```, a bitset corresponds to the combination of outcomes that a student has fulfilled (or will have fulfilled).
It was possible to store every combination of outcomes as bitsets since the constant of only 13 outcomes to fulfill was small enough to calculate every combination of outcomes.
- ```search``` is used when a user wants to search for courses. Under each branch of the node, there is a ```min_courses``` property, which has the minimum amount of courses needed to fulfill all of your Gen Ed requirements as well as the outcomes of those minimum amount of courses stored as a summed bitset.
- The final root is the ```users``` which is where the user's userID, their previous courses and courses that they expect to take (which the user picks in the app) are stored. As users select classes from their search, those are added to courses that they are expected to take and if they take all of those classes, then they will be on track to fulfill all of their Gen Ed outcomes by the time they graduate.

The backend of our application acts as a giant lookup table with all of the possible combination of General Education Outcomes. This was possible because the constants are small enough where it was possible to compute every combination (this was an NP-Complete Problem).  

