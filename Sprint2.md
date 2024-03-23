## Objective


(i) Design your application's UI, going through everything you thought of during the design thinking phase. 

(ii), you will start working on your product backlog, developing features whilst applying the concepts shown in class about architecture, design and design patterns.

**Table of content**
 1. [MS6](https://github.com/ISIS3510-202410-Team11/Wiki/wiki/Sprint2:-MS6)
 2. [MS7](https://github.com/ISIS3510-202410-Team11/Wiki/wiki/Sprint2:-MS7)

### 1. [Max 0 points] Business questions (BQs). List all the business questions that you
will implement, in this sprint, with their respective type (and rationale if necessary).
The implemented BQ should be part of the list you made for the Sprint 1
deliverable. (This is evaluated in the Wiki). Remember it is mandatory that the BQs
must be implemented in the analytics system.

**Type 2:**
- How many features after logging does the driver profile use before they reach to finally to “create a trip” feature? 


Justification: This question focuses on understanding if the driver type of profile is taking too much time to find the main feature to create trips. How can we make this process faster and easier for the user. 



### 2. [Max 5 points] Analytics pipeline (AP). Describe and deliver a diagram of your design of your analytics stack/pipeline. (This is evaluated in the Wiki).

![pipeline](https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/d4f9243c-c7c2-494f-8969-f4f4f97a012a)



The data capture process occurs on mobile devices, where user clicks and access to specific features are recorded and subsequently sent to the data ingestion section.

Here, databases related to authentication analytics, travel creation analytics, travel subscription analytics, and review analytics are stored. We utilize Firebase for this purpose. It's important to note that these analytics databases primarily contain information regarding user interactions with the system, such as feature usage, time spent on tasks, responses to notifications, and other system-related metrics. These analytics databases are intended to address various business questions.

Then, we have the data processing section, which utilizes Cloud Functions provided by Firebase. This enables us to clean the data and ensure its consistency and completeness.

The cleaned data is then stored in a Firebase Realtime Database, which is connected to the data processing phase carried out with Dask. Finally, the analyzed data is presented using Power BI.

Pipeline iOS

![DataPipelineRideShare](https://github.com/ISIS3510-202410-Team11/Wiki/assets/69738827/60bf1d99-94d9-4741-9b64-318d0e162e1a)

The datasources are based on users information, which comes from user db information to all the sensors the users normally use or do not. We are able to collect app information which refers to time spent on app, clicks on certain features, etc. With all these data collected, the idea is to transform it into different JSON files, which are compatible with Firebase storage system. Once all the data is transformed into JSON, it can be stored as documents. Firebase works with documents so keeping a constant structure is important for the different files. 

Once data is stored in the same format, data can be transformed into valuable information. In that process, Tableau will be the tool to display various dashboards that compare and contrast all kind of information. After doing, some analysis of the information with dashboards, and other visualization tools, important decisions can be taken. Those decisions may answer the business questions defined on Design Thinking process. And, might give us insights for our app.

### 3. [Max 15 points] Architectural design (AD), You should provide a complete
architecture design that shows us the Architecture design, architecture, and
design patterns and tactics that you are going to use. To show these architecture
design choices use as many diagrams as needed. Remember that all the artifacts
should have a rationale that helps the reader understand the diagram. A diagram
without rationale will not be valid. (This is evaluated in the Wiki)

Architecture Design Swift (iOS)

![DeploymentRideShare](https://github.com/ISIS3510-202410-Team11/Wiki/assets/69738827/aa89f354-934c-4e7e-ba15-04421824d56c)

The way the flow works is: From the users device the app will be executed. The first step for the user is to login/sign in, in other words, authenticate using firebase authentication system. Once the user is authorized, it will be available for him the Views that compose the app. Base on the users role some views will be displayed or not. Once the user arrives to any view and performs any trigger action, the view model (which has the logic) will interact him the user in order to deliver the service. During that process the views will be updated thanks to the Observable pattern, which allows viewmodels to communicate with views without giving any chances to any view to know something about the viewmodel. The viewmodel will use the model to instance the different objects and create value with them, which is, deliver the service. In all the steps to deliver the service, if the user entered any information by forms or just any action (app data such as clicks, time, ect), data can be stored into Firebase.

For more detail:
[PatternsJustificationiOS](https://github.com/ISIS3510-202410-Team11/Wiki/files/14729890/PatternsJustification.pdf)



### 5. [Max 10 points] Viva Voce – Part 1 (AP and BQ). You should be able to justify and
explain the implemented analytics pipeline and X business questions (BQ). (This is
evaluated in the Viva-Voce)
X = is equal to the number of members in the group. Each of you Should
implement one BQ.

### 4. [Max 0 points] List of implemented features (IF). List all the features implementedin this sprint. (This is evaluated in the Wiki)

- 1. Authentication of the user 
- 2. Creation of a trip
- 3. Subscribe to a trip
- 4. Visualice the trips created
- 5. Filter trips.

iOS team:
1. Authenticate users using database service Firebase (log in / sign in)
2. Choosing location from a real time map
3. View the different offers for the location the user chose
4. Register a vehicle for a driver using camera or album photos
5. Use phone accelerometer (it can be used to determine accidents)


### [Max 10 points] Viva Voce – Part 1 (AP and BQ). You should be able to justify and
explain the implemented analytics pipeline and X business questions (BQ).

iOS team chose Business Question #2.
How many features after logging does the driver profile use before they reach to finally to “create a trip” feature? 

### 6. [Max 15 points] Viva Voce – Part 2 (AD implementation and Arguments).
Implement X architectural and design patterns in mobile applications. You should
be able to justify your design choices by explaining the usage of styles and design
patterns in the proposed solutions. (This is evaluated in the Viva-Voce)
X = is equal to the number of members in the group. Each of you should
implement at least one. 

### 7. [Max 15 points] Viva Voce – Part 3 (GUI). Implement X views per platform. You
must code them and be able to justify and explain them. (This is evaluated in the
Viva-Voce)
X = is equal to the number of members in the subgroup. Each of you should
implement at least one view. 

iOS team views correspond to implemented features.

### 8. [Max 35 points] Viva Voce – Part4 (IF). You must be able to present and justify all
the implemented features. (This is evaluated in the Viva-Voce) You should at least
implement per platform:
a. 1 functionality that uses at least one sensor in the phone.
b. 1 functionality that answers type 2 questions.
c. 1 functionality that is context aware.
d. 1 functionality that is considered smart features.
e. 1 functionality that allows users authentication.
f. 1 functionality that uses external services. (One functionality different form
authentication should be connected to the backend).


### Ethical component
[Video](https://www.canva.com/design/DAGAPC-3yHA/Onw3E5uSEs8AYX5EFmG8KQ/watch?utm_content=DAGAPC-3yHA&utm_campaign=designshare&utm_medium=link&utm_source=editor)


[Max 20 points] You use the existing repository tools (i.e., Milestones, issues,
squash and merge request/approval, Kanban board, verbose commits). These
points will be graded considering the completeness of the tasks.

[Kotlin](https://github.com/orgs/ISIS3510-202410-Team11/projects/3)
[Swift](https://github.com/orgs/ISIS3510-202410-Team11/projects/1)
