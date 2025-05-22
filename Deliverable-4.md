# 1. Project requirements

| Requirement identifier | Requirement Description | Developed (Yes/No) | Sprint |
|--------------|--------------|--------------|--------------|
| FR-01 | When an article is analyzed, the system shall save it in the database | Yes | 2 |
| FR-02 | The system should show the latest news on the main page | Yes | 4 |
| FR-03 | The system should allow the user to see an average credibility of the news that he has verified | Yes | 1 |
| FR-04 | The user can verify a new with a link | Yes | 3 |
| FR-05 | The system shall notify the user with a clear error message if the analysis process fails or if the input is invalid | No | 4 |
| FR-06 | For each analyzed article, the system shall provide a detailed explanation of the credibility score | Yes | 3 |
| FR-07 | The user can verify a new with a plain text | Yes | 3 |
| FR-08 | The system shall integrate with external fact-checking APIs to enhance the credibility assessment process | Yes | 4 |
| FR-09 | The system shall provide real-time feedback to users as the analysis is being processed | Yes | 2 |
| FR-10 | The user shall have the possibility to search already verified news on the google fact check api | Yes | 2 |
| FR-11 | The system shall analyze the news based on 4 parameters | Yes | 4 |
| FR-12 | Users shall be able to create an account and log in to access additional features such as saved articles and personalized recommendations | Yes | 2 |
| FR-13 | The system shall support news verification in at least three major languages, including English and Spanish | Yes | 4 |
| FR-14 | The system shall give a credibility score between 1 and 100 | Yes | 4 |
| FR-15 | The user shall have the ability to search in the database for verified news uploaded by other users | No | 4 |
| FR-16 | The system shall provide a user dashboard that allows users to track previously analyzed news articles and their results | Yes | 3 |
| FR-17 | The system shall allow users to copy the results of an analysis with a single click | Yes | 4 |
| FR-18 | If the user submits an article for verification, the system shall assess the credibility of the article using machine learning | Yes | 3 |
| FR-19 | The user shall be able to access the history search | Yes | 3 |

# 2. System design

## _2.1. Deployment View_

Diagram made with Draw.io

![Deployment](https://github.com/user-attachments/assets/1986f04b-cb83-481b-9d85-5e3ea5ce2725)

## _2.2. Implementation View_

Diagram made with Draw.io

![image](https://github.com/user-attachments/assets/05c5bcc9-b747-4cd6-a12f-34299927844c)

## _2.3. Data Model_

Diagram made with Draw.io

![image](https://github.com/user-attachments/assets/3e736ceb-427d-4a28-9b4a-fdfb975205f6)

# 3. Usability analysis.

| Comment/Observation | Possible Improvement Action | Improvement Implementation (Yes/No) |
|--------------|--------------|--------------|
| The functionality is good | I don't like the background | No |
| I like the dashboard | I don't like the frontend | No |
| The analysis is good | The app should be more intuitive | No |

# 4. Repository.

https://github.com/ThePalace-EAFIT/ClearNews

# 5. Video.

https://youtu.be/91dvOtP6a_0

# 6. Project management.

## _6.1. Backlog._

https://github.com/users/ThePalace-EAFIT/projects/1/views/1

## _6.2. Weekly meetings._

### XIV. Weekly 14: 2025-04-29

**Santiago Vélez**  
What did I do?  
I made corrections to the implementation view diagram.  
What difficulties did I have?  
Understanding some of the errors pointed out during the previous review.  
What will I do?  
Help organize the work for the fourth delivery.

**Santiago Palacio**
What did I do?  
I continued with the application development.  
What difficulties did I have?  
Integrating some backend features correctly.  
What will I do?  
Keep working on the development to meet the delivery requirements.


### XV. Weekly 15: 2025-05-09

**Santiago Vélez**  
What did I do?
I corrected the data model diagram.  
What difficulties did I have? 
Aligning the changes with the current implementation.  
What will I do? 
Review the remaining diagrams to ensure consistency.

**Santiago Palacio**  
What did I do?  
I translated the application into Spanish and Portuguese.  
What difficulties did I have?  
Making sure the texts were properly translated using `.po` files.  
What will I do?  
Validate that internationalization works throughout the app.


### XVI. Weekly 16: 2025-05-14

**Santiago Vélez**  
What did I do?  
I improved the frontend for better user experience.  
What difficulties did I have?  
Aligning styles and components across screen sizes.  
What will I do?  
Collaborate on final testing of the application.

**Santiago Palacio**  
What did I do?  
I finished the complete development of the app.  
What difficulties did I have?  
Solving issues with AI verification and session handling.  
What will I do?  
Prepare the app for cloud deployment.


### XVII. Weekly 17: 2025-05-20

**Santiago Vélez**  
What did I do?  
I conducted a usability analysis with other classmates.  
What difficulties did I have?  
Coordinating the group and gathering useful feedback.  
What will I do?  
Incorporate the suggestions from the usability review into the design.

**Santiago Palacio**  
What did I do?  
I deployed the application to AWS.  
What difficulties did I have?  
Correctly setting up the database and production environment.  
What will I do?  
Monitor the application and ensure its stability.

## _6.3. Retrospective._

In Sprint 4, we successfully completed development and deployed the application, meeting the stated requirements. The implemented functionality is robust and operational, which was a positive result for the team. 

However, we identified that the interface could be improved, especially in terms of usability. We received a suggestion from the professor regarding the location of the search bar, indicating that it would be more appropriate to place it on the home page. As an action for the next sprint, we plan to redesign the home interface and include the search bar in a visible and accessible location. We will subsequently validate with the professor or users whether the improvement meets expectations.
