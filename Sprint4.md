### 1. [Max 10 points] Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data. (This is evaluated in the Wiki)

The application offers a comprehensive, secure, and user-friendly platform for both users and drivers. It improves daily traveling experiences to the university through advanced navigation features, ensures flexible and sustainable transportation options, and provides detailed historical data for user convenience. The integration of customer service mechanisms and robust business analytics further strengthens the application's value, making it a reliable and insightful tool for all stakeholders with a analitica pipeline.







### **Swift**

### Listed Features

* LogIn/SignUp: It is essential for creating and managing user accounts.
* LogIn with FaceId: Provides additional comfort and security.
* Create user/driver: Essential to differentiate between users looking for trips and drivers offering services.
* Create car: Required for drivers to register their vehicles.
* Create trip: It is the core functionality of the application.
* Map creation: It provides the basis for all navigation functionalities.
* Search a location with autocomplete: Improves the user experience by making it easier to search for destinations.
* Create a route to the destination and estimates time: Crucial for travel planning.
* Pick a driver from specific ride: Provides flexibility and options to users.
* Payment process (no API for payment yet): Fundamental for the monetization of the service.
* Create a shared bike trip: Promotes sustainability and adds a transportation option.
* Get historical trips: Allows users to review their previous trips.
* Get historical bike shared trips: Similar to previous trip review, bike specific.
* Create PQR: Provides a channel for customer service.

### Implemented Business Questions

* Type 1: How much time does the app’s payment take to be displayed and in what distribution of operative system?
* Type 1: How many rides are being offered per hour during peak times? (7:00am to 9:00am & 3:00pm to 5:00pm)
* Type 2: How many features after logging does the driver profile use before they reach to finally to “create a trip” feature?
* Type 3: Would you rather have more payment options available? What are they?
* Type 3: What is the frequency of use of each available payment option in a week and month?
* Type 4: How many times does a user use the app to travel to the university?

These questions analyze various aspects of ride-sharing app usage and performance. The time it takes to process payment and how it varies by operating system, the number of trips offered during peak hours, and how many features a driver uses before creating a trip are investigated. User preferences regarding the availability of more payment options and the frequency of use of each current option are also evaluated. Finally, it is analyzed how many times users use the application to travel to university. These analyzes seek to improve efficiency, the user experience and adapt the service to their specific needs.

### New Business Questions for this sprint (they could as BQ to analyze)

* Type2: What are the most common complaints or issues reported by users during their ride?
* Type2: How satisfied are users with the booking process for shared rides? Which are the most common problems reported by each type of user (driver and passenger)?
* Type4: Is the app being used as constantly as before (measure in weeks, months, semester)?

These questions explore the most common complaints or problems reported by users during their trips are analyzed, and user satisfaction with the ride-sharing reservation process is measured, identifying the most frequent problems for both drivers and passengers. In addition, it is evaluated whether the application continues to be used with the same frequency over time, considering weekly, monthly and semi-annual periods. These analyzes seek to identify areas of improvement in the service and evaluate consistency in the use of the application to ensure a positive and sustained user experience.

### Proposed Revenue Model

RideShare, operates on a commission-based revenue model, wherein we retain an 11% fee from each transaction facilitated through the platform. This means that when users utilize our app to find ride partners and share costs, we retain a percentage of the total fare as our revenue. This approach allows us to generate income in proportion to the number of successful transactions facilitated through our platform, while providing a valuable service of connecting individuals for shared rides.

### Collected Data (possible metrics)

Users
* Users Active per day
* User growth rate per semester/month
* Users per trips

Places
* Most Common destinations from the university
* Less Common destinations from the university

Schedules
* Time frames with more student traffic
* Less active times
* Time frames with more created rides


### 2. [Max 40 points] Design, implement and justify micro-optimization strategies within the app. For this you have to first evaluate the performance using the profiling tool before the micro-optimization implementation, then implement the optimization, finally use the profiling tool again to test the modified features. (This is evaluated in the Wiki)

#### **Swift: Before Micro optimizations**
<img width="2560" alt="UIHierarchyMap" src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/66105423/fe05a02f-e997-4a05-af45-023393f91582">


We can see in the left corner the concept of a ZStack. The zstack is a stack in the 'z' axis. This stack manages the views in the proper way so it does not overdraw. This way of managing view is the right one. Also, we can see that the reading is in average 63,0 MB, this increase is because the map requires network always as it is always fetching information to keep drawing. That's why the memory consumption increased from 263 to 271 MB. Finally, in the center we can also see there are more writing (red) operations than reading (blue), this happends because the map is always drawing and constantly getting user's location when updated.


<img width="2560" alt="UIHierarchyProfile" src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/66105423/a569d690-19d0-42cd-bea7-6356924080fc">


In this case, we are in a different view. This view does a higer number of reading operations (blue) compared to map view. The reason behind it is that is a view just to show some information and it has storage and catching strategies, so that, that specific view is always reading other places. When there is network, it reads from there, when not, it reads from cache and local storage. Besides that, the usage comparison is very similar between both views, which means the amount of processes done in both views is similar.

### Posible Micro-optimizations

* Define the map region just when showing the map (less memory usage and less secondary tasks for main thread)
* Use the fetching in the profile view with asyn/await functions in order to optimize time
* Check if it is possible to remove NavigationLinks but keep just some NavigationStacks for login/registration/signup views

#### **Kotlin: Before Micro optimizations**

##### **Memory use**



<img src= https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/f30d87df-41e7-4509-95cb-c4d2dd9b28f7 width="800"/>

A large part of the consumption is due to code and graphics.

<img src= https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/86009014-4e8d-4a79-a715-6111fa31ffa0 width="200"/>

##### **CPU usage**


<img src=https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/0657acf9-2b47-4eb4-baad-48c8b3fa0441 width="800"/>

CPU usage is low, actually around 6%, and at worst, 16%

**Overdrawing and GPU rendering**

<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/72961adb-24f9-4536-93ca-24c28fc121cc" alt="WhatsApp Image 2024-05-26 at 21 57 07" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/53993021-bdf5-44d5-a04c-397511e64cab" alt="WhatsApp Image 2024-05-26 at 21 57 11" width="300"/>



<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/71584e71-a5f8-477b-b5a3-2bb437edebdf" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/5cc6f2ff-5b54-4faf-938e-d256cde92cf3" width="300"/>


<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/dd60401d-f0db-4590-81d0-ecae1b4b8925" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/78fd0b15-911f-426c-bea6-3e07e4dde74a" width="300"/>

Generally, there are no issues with overdraw, but it does occur in the pop-up.

Based on the above, the following strategies will be followed:

- Check if there is unnecessary use of wrappers instead of primitive types: We must avoid using wrapper classes when primitives are enough. Wrapper classes consume more memory than primitives, impacting memory efficiency.


- Avoid using findViewById excessively: Minimize the use of findViewById within frequently called code blocks to enhance performance. Consider using view binding or data binding to access views more efficiently.

- Prefer RelativeLayouts and ConstraintLayouts over nested LinearLayouts: Use RelativeLayout or ConstraintLayout instead of nested LinearLayouts to flatten the view hierarchy and improve layout performance.

- Use component with transparent background to avoid overdrawing.


- Utilize weak references for objects that may cause memory leaks, particularly in contexts where objects are retained longer than necessary. To have a better management of memory.


#### **Kotlin: After Microoptimizations**

**Memory Management**

<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/8e424aa5-8f3f-4a2a-b187-cbd416c07379" width="800"/>
As we can see in the picture most of the memory is related to code there is a decrease in the use of memory for graphics however it is still high for code.


**CPU usage**

<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/338528a7-fc82-497d-b5cd-390b20df5f69 " width="800"/>

The consumption of CPU has gone lower 8% almost.
 
**Overdrawing**


<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/f8d206da-4ca9-4bca-84e1-d6e980973fb3 " width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/a67ee6f5-90b4-4ee8-8905-1ea31f542305" width="300"/>


<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/048a1938-db10-42ee-a9b2-d1f4d0cdc5cb " width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/c4024208-d23f-4d34-b513-3d78fc5e8687" width="300"/>

<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/bcbf7b6a-13a0-4f61-a371-bf0252af805c" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/b3e91e10-f8c8-476b-87a7-8c71fb6a4290" width="300"/>

We have improvements, we can see improvements with the rendering and overdrawing. 

### 3. List all the functionalities and design details that you implemented for this sprint, in the WIKI. If you do not do this, you are not enabled to present the oral exam and you are going to score 0 in the deliverable and Oral Exam. This includes:
- List all the features that you will deliver in this sprint (including those that you already had in Sprint 2, You should differentiate which functionalities correspond to Sprint2 , which to sprint 3 and which to sprint 4).

- Specify what are your BQs for this sprint (You should differentiate which BQs correspond to Sprint 2, which to sprint 3 and which to sprint 4).
- Specify what is your eventual connectivity strategy(ies).
- Specify what is your local storage strategy(ies).
- Specify what is your multi-threading strategy(ies).
- Specify what is your caching strategy(ies).

### **Swift**

### Eventual Connectivity Strategy(ies)

* Network falling back to cache: Historical trips information is displayed from cache when there is no connection. This is because the information is easy to store as it is plain text and, the profile a main view, so it is important to keep it shown, even though, it is not the most recent version when network connection fails.
* Cached on network response: When showing the historical views, if there is no connection, some generic icons will be shown as vehicle image. When the connection is back, the image gets loaded to local storage after the connection to internet. The idea is to show icons while the vehicles images are downloaded and shown in the UI.
* Generic callback: When creating a PQR, if there's is no connection, the request won´t be created so a message will be displayed instead.

### Local Storage

* Icons local storage of the vehicles that can provide a service. The new implementation will be done in the Activity app section, which means, the historic trips of an user.

### Multi-threading strategy

* All new views that require fetching, will use async/await functions. The fetch will be done as a thread while the publishing process will be done on the main thread.

### Caching strategy

* The historical trips view will be using cache. When there´s a loss in connectivity, just the last 3 trips done by the user will be shown. Which means, the 3 most recent trips will be saved on cache.

### New Business Questions

* Type2: What are the most common complaints or issues reported by users during their ride?
* Type2: How satisfied are users with the booking process for shared rides? Which are the most
common problems reported by each type of user (driver and passenger)?
* Type4: Is the app being used as constantly as before (measure in weeks, months, semester)?

### **Kotlin**


Android kotlin Group
a. List all the features that you will deliver in this sprint (including those that you already had in Sprint 2, 3).

Show most popular destinations.
Sign Up
Log In
Create Vehicle ( the use of camera as sensor)
Add location
Search for Trip (using a map, gps, and latitud longitud to street name API)
Show trips available.
Show historical trips.


b. Specify what are your BQs for this sprint.

BQ type 2: How many clicks it takes to create a trip.

c. Specify what is your eventual connectivity strategy(ies).

Eventual Connectivity scenario 9: The form of the vehicle created is send after connectivity is recovered.
Eventual Connectivity scenario 8: The user is filling the form and the network connection is gone, acceptable values for color and mark in the the vehicle form are stored in the cache waiting for network connection to be updated.
Eventual connectivity scenario 2: When connectivity is recovered sign up form is send.
Eventual connectivity scenario 6 and 7: After losing connection saved trip are shown and it is updated after recovering connection


d. Specify what is your local storage strategy(ies).

Save photos of the vehicle form.
Eventual connectivity scenario 6 and 7: In shared preferences the top 5 most popular locations are saved in shared preferences.
Eventual connectivity : In shared preferences name, email and password are saved so that if the app is closed this information is recover in shared preferences.

e. Specify what is your multi-threading strategy(ies).

Coroutines with the http consultations of translation of latitud longitud to street names.
Coroutines to check connectivity.
Coroutines when saving in sharedpreferences popular locations.
coroutines to access shared preferences.

f. Specify what is your caching strategy(ies).

caching strategy in the vehicle form, the color and mark optional values are stored in the cache, if the network comes back then they are updated.
caching strategy to search trips.

### 5. Ethical component.

- [Sprint4EthicalComponent](https://www.canva.com/design/DAGGF-Lo2Ks/LStcvaKAm2j5dMINO-IvTg/watch?utm_content=DAGGF-Lo2Ks&utm_campaign=designshare&utm_medium=link&utm_source=editor) 


- [SPRINT4_Ethical component_video.zip](https://github.com/ISIS3510-202410-Team11/Wiki/files/15451687/SPRINT4_Ethical.component_video.zip)

### 6. Kan ban
[Kotlin](https://github.com/orgs/ISIS3510-202410-Team11/projects/3)
[Swift](https://github.com/orgs/ISIS3510-202410-Team11/projects/1)
