## Objective

(I) - Construct a Analytics Pipeline, eventual connectivity, activities stack and lifeCycle
(II) - Local storage and Eventual Connectivity
(III) - Review performance, builds and runs.
(IV) - Performance and Caching


#### 2. [Max 15 points] Design solutions with eventual connectivity strategies and argue your choices. You must describe which eventual connectivity scenarios are you going to manage. Moreover, you should describe your eventual connectivity scenarios and show how the app behaves on them (This is evaluated in the Wiki)

Description of all quality scenarios in the following file:

[eventual connectivity scenarios.pdf](https://github.com/ISIS3510-202410-Team11/Wiki/files/15137773/eventual.connectivity.scenarios.pdf)


#### 3. [Max 10 points] Implement X business questions (BQ). These questions are different from the BQs from Sprint 2. (This is evaluated during the Viva voce)


a. X = is equal to the number of members in the group. Each of you Should
implement one BQ.
These X questions must be different from the Sprint 2 deliverable.
“Ideally your questions have to come from Sprint 1 definition deliverable; if you change
them you have to keep in mind that per each type of question you should have at most
an specific number of questions.“

#### 4. [Max 20 points] Implement at least 1 multi-threading/concurrency strategy per mobile app. In the case that the functionalities of sprint 2 do not require this type of strategies, you should implement a new functionality in your apps. (This is evaluated during the Viva Voce)

#### 5. [Max 20 points] Implement at least 1 strategy for managing local storage per mobile app. In the case that the functionalities of sprint 2 do not require this type of strategies, you should implement a new functionality. (This is evaluated during the Viva Voce)

#### 6. [Max 20 points] Every functionality in the apps has their corresponding eventual connectivity strategy implemented. In the case that the functionalities of sprint 2 do not require this type of strategies, you should implement a new functionality. (This is evaluated during the Viva Voce)

#### 7. [Max 20 points] Implement at least 1 caching strategy per mobile app. In the case that the functionalities of sprint 2 do not require this type of strategies, you should implement a new functionality. (This is evaluated during the Viva Voce)

#### 8. [Max 20 points] You are able to explain local storage, eventual connectivity, caching, multi-threading strategies implemented by any of the other team members working on the same platform. (This is evaluated during the Viva Voce)



#### 9. List all the functionalities and design details that you implemented for this sprint, in the WIKI. If you do not do this, you are not enabled to present the oral exam and you are going to score 0 in the deliverable and Oral Exam. This includes:

a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
b. Specify what are your BQs for this sprint.
c. Specify what is your eventual connectivity strategy(ies).
d. Specify what is your local storage strategy(ies).
e. Specify what is your multi-threading strategy(ies).
f. Specify what is your caching strategy(ies).


### Android kotlin Group

a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
   - Show most popular destinations.
   - Sign Up
   - Log In
   - Create Vehicle ( the use of camera as sensor)
   - Add location
   - Search for Trip (using a map, gps, and latitud longitud to street name API)
   - Profile of the user

b. Specify what are your BQs for this sprint.
   - BQ type 2: How many clicks it takes to create a trip.

c. Specify what is your eventual connectivity strategy(ies).
   - Eventual Connectivity scenario 9: The form of the vehicle created is send after connectivity is recovered.
   - Eventual Connectivity scenario 8: The user is filling the form and the network connection is gone, acceptable values for color and mark in the the vehicle form are stored in the cache waiting for network connection to be updated.
   - Eventual connectivity scenario 2: When connectivity is recovered sign up form is send.
   - Eventual connectivity scenario 6 and 7: After losing connection saved trip are shown and it is updated after recovering connection
 


d. Specify what is your local storage strategy(ies).
   - Save photos of the vehicle form.
   - Eventual connectivity scenario 6 and 7: In shared preferences the top 5 most popular locations are saved in shared preferences.
   


e. Specify what is your multi-threading strategy(ies).
   - Coroutines with the http consultations of translation of latitud longitud to street names.
   - Coroutines to check connectivity.
   - Coroutines when saving in sharedpreferences popular locations

f. Specify what is your caching strategy(ies).
   - caching strategy in the vehicle form, the color and mark optional values are stored in the cache, if the network comes back then they are updated.

### Swift Group

a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
   - LogIn/SignUp
   - LogIn with FaceId
   - Create user/driver
   - Create car
   - Create trip
   - Map creation
   - Search a location with autocomplete
   - Create a route to the destination and estimates time
   - Pick a 'driver' (specific ride)
   - Payment process (no API for payment yet)

b. Specify what are your BQs accumulative.
   - Type 1: How much time does the app’s payment take to be displayed and in what distribution of
operative system?
   - Type 1: How many rides are being offered per hour during peak times? (7:00am to 9:00am & 3:00pm
to 5:00pm)
   - Type 2: How many features after logging does the driver profile use before they reach to finally to
“create a trip” feature?
   - Type 3: Would you rather have more payment options available? What are they?
   - Type 3: What is the frequency of use of each available payment option in a week and month?
   - Type 4: How many times does a user use the app to travel to the university?

c. Specify what is your eventual connectivity strategy(ies).
   - Network falling back to cache: Profile information is displayed from cache when there is no connection. This is because the information is easy to store as it is plain text and, the profile a main view, so it is important to keep it shown, even though, it is not the most recent version when network connection fails.
   - Cached on network response: When creating a car, if there is no connection, some generic icons will be shown as car image. When the connection is back, the image gets loaded to local storage after the connection to internet. The idea is to show icons while the car images are downloaded and shown in the UI. This is very positive as it makes sure the user does not experience white spaces or no image generic icons. When a user is created with connection (or after getting back the connection), it is saved on cache in order to update the profile information.
   - Cache the network: When a user is filling the forms to create a car, the information of the car gets saved in cache first and once there is connection, it is sent to Firebase. The idea behind it is to avoid losing the information the user put in the forms, so that, in case the network fails, when the connection is back, all data from the forms will not be lost, which is valuable in terms of user's time.
   - Network only: When creating a user or any object. When using any map functionality. The reason behind is that, we want to create objects so we need a connection to send the POST request. Also, when using the map, as it is an API, connection is needed to see the map, search a place and generate a route with calculated times. The only information stored is after the trip is created is both locations. 
   - Generic callback: Most functionalities when something goes wrong and is not managed, usually more for map features. When there is no connection, the map might fail. The idea is to manage the error showing all type of messages to the user to make sure the user understands is a problem with network, not the app. 

d. Specify what is your local storage strategy(ies).
   - Store icon images for the cars that a driver has created

e. Specify what is your multi-threading strategy(ies).
   - Threads for consulting firebase documents

f. Specify what is your caching strategy(ies).
   - Permanent cache for profile information
   - Cache for creating a car forms

#### Ethics [max 46 points] – See syllabus for instructions and more information in the competences sheet. [Deadline is the same as the deliverable NOT the co- evaluation

- [Video](https://www.canva.com/design/DAGDMKrRSFk/IDadt-vt_S20TP6M2qn3lA/watch?utm_content=DAGDMKrRSFk&utm_campaign=designshare&utm_medium=link&utm_source=editor)


[SPRINT3_Ethical component_video.zip](https://github.com/ISIS3510-202410-Team11/Wiki/files/15137136/SPRINT3_Ethical.component_video.zip)


