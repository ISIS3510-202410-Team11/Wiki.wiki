## Objective

(I) - Construct a Analytics Pipeline, eventual connectivity, activities stack and lifeCycle
(II) - Local storage and Eventual Connectivity
(III) - Review performance, builds and runs.
(IV) - Performance and Caching


#### 2. [Max 15 points] Design solutions with eventual connectivity strategies and argue your choices. You must describe which eventual connectivity scenarios are you going to manage. Moreover, you should describe your eventual connectivity scenarios and show how the app behaves on them (This is evaluated in the Wiki)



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


Paola Andrea Campiño:

a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
   - Show most popular destinations.
   - Sing Up
   - Search for trip (using a map, gps, and latitud longitud to street name API)
   - Profile of the user
b. Specify what are your BQs for this sprint.

c. Specify what is your eventual connectivity strategy(ies).
   - Kotlin: Eventual connectivity scenario 1: When connectivity is recovered sign up form is send.

d. Specify what is your local storage strategy(ies).

e. Specify what is your multi-threading strategy(ies).
   - Coroutines with the http consultations of translation of latitud longitud to street names
   - Coroutines to check connectivity.
f. Specify what is your caching strategy(ies).

Cristian Caro

a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
   - Map creation
   - Search a location with autocomplete
   - Create a route to the destination and estimates time
   - Pick a 'driver' 
   - Payment process (no API for payment yet)
b. Specify what are your BQs for this sprint.


c. Specify what is your eventual connectivity strategy(ies).
   - Swift: Scenario 3
   - Swift: Scenario 4
   - Swift: Scenario 5

d. Specify what is your local storage strategy(ies).
   - Swift: None

e. Specify what is your multi-threading strategy(ies).
   - Threads for consulting firebase documents

f. Specify what is your caching strategy(ies).
   - Swift: Cache aka User defaults for scenario 5

#### Ethics [max 46 points] – See syllabus for instructions and more information in the competences sheet. [Deadline is the same as the deliverable NOT the co- evaluation

- [Video]()


