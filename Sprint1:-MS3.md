<!-- toc -->

## Objective
- Start to think more on the users experience.
- Make detailed descriptions  of the intended/expected experiences your app will provide, but always thinking from the users' perspective.
- Select two proposals of solution and complete them with descriptions of functional and quality scenarios, and a data architecture that will support the analytics/ML-based engine.
----
## MS3 Deliverables:

1. ### Brainstorming process
    After the previous brainstorming that you can find [here](https://github.com/ISIS3510-202410-Team11/Wiki/wiki/Sprint1:-MS2-Ideate-and-Prototype#brainstorming-sustainable-transportation-on-a-university-campus), we have have decided to focus on the Sustainable transportation on a university campus problem.

   After reviewing the idea, some things have been added, in relation to the main issues to review:

   1. User authentication for a safe rideshare agreement in Wheels.
   2. Chaos in the WhatsApp groups for in Wheels.
   3. Unreliable payment process in Wheels.
   4. Abuse of arbitrary passenger selection by the drivers in wheels.
   5. No feedback from passengers or drivers in Wheels.
   6. No passenger tradability for the driver, making it impossible to identify passengers that did not paid previously in Wheels.
   7. Options like didi/uber and other apps are pricey.


   with the new brainstorming we have a few new possible solutions:


   **Solutions categorized in "The Rational Choice we have":**
    1. Anonymous offers for car pulling, while having a way to trace back the profile. 
    2. pay before using the service.
    3. Charge the user if the waiting time is missed or if it is canceled before 30 minutes before the trip.
    4. Authentication of user, by using the university email.
    5. Expand transportation methods such as motorcycles and bicycles.
    6. Expand the pay options (ej. nequi).
    7. Avail options to block passenger for behavioral reasons .


   **Solutions categorized in "The most likely to delight":**
    1. QR to verify if the person has arrived on time and the service is going to be provided.
    2. Code similar to google authenticator if qr is not a option for the user.
    3. Rating system for the conductor.

   **Solutions categorized in "The Darling":**
    1. The possibility to create groups to share bike trips.
    2. Accommodate the vehicle to the necessity of the user. If they are carrying projects and need space.

   **Solutions categorized in "The long shot":**
    1. Membership with surprises and free rides.
    2. Marketplace to buy a vehicle.
    3. mini-games to test cognitive abilities of the driver before the ride.

2. ### Problem descriptions and the decision
   After brainstorming, our group collectively decided to focus on the issue of sustainable transportation on campus. This decision was based on the findings during our brainstorming session, which you can explore [here](https://github.com/ISIS3510-202410-Team11/Wiki/wiki/Sprint1:-MS2-Ideate-and-Prototype#brainstorming-sustainable-transportation-on-a-university-campus). We found it easier to converge on ideas, and this issue had a greater number of ideas rooted in 'rational choice.' Additionally, there was a deeper understanding of the problem . It is a topic that many of us casually discuss, and as a result, we have developed a profound understanding of it.

   In contrast, when considering the 'Recycling Points in Bogotá,' we discovered that it presented a more creative challenge. Given the various ways to promoting ideas and lifestyles, during the brainstorming process is was difficult to converge on a central concept for the app.

3. ### Empathy maps
- [Empathy map Paola Campiño](https://drive.google.com/file/d/1ArrYEVD7aZF5jwQtUHUXdMGIgVIL74Gf/view?usp=sharing)
- [Empathy map Pablo Junco](https://www.canva.com/design/DAF8T18YP_8/b7KMuMJvm03Xcp-6zdVLKg/edit?utm_content=DAF8T18YP_8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Empathy map Cristian Caro](https://www.canva.com/design/DAF8VAqSAVM/9ZmImBxP4peYwP8FgsfLsA/edit?utm_content=DAF8VAqSAVM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Empathy map Sebatian Pedraza](https://www.canva.com/design/DAF8V4sGSKg/7V3KnzhmKBCcv2fqNdNleg/edit?utm_content=DAF8V4sGSKg&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Empathy map Juan Alejandro Charry Gavilan](https://drive.google.com/file/d/1nvmGl4dsu-tI6UT627OcCLxBRw9WBiFe/view?usp=sharing)
- [Empathy map Alessandro Metzger](https://uniandes-my.sharepoint.com/:p:/r/personal/g_metzger_uniandes_edu_co/Documents/Presentaci%C3%B3n.pptx?d=wb7a25996832a4550b2e2d2325f988d6c&csf=1&web=1&e=9KBAut)

4. ### Personas
 - [Personas: Transmilenio User that does **not** use Wheels](https://drive.google.com/file/d/1_6qWaE3lxBo4TrXcLgD2_dXLLu0tI8pN/view?usp=sharing)
 - [Personas: Student that can drive to university](https://uniandes-my.sharepoint.com/:p:/r/personal/g_metzger_uniandes_edu_co/Documents/Presentaci%C3%B3n1.pptx?d=w1403a8b84ee24b12be6ab514ad7bc5c4&csf=1&web=1&e=1UaEjY)

 - [Persona: Student passenger](https://github.com/ISIS3510-202410-Team11/Wiki/assets/66105423/c7b2a9e1-e4fe-43d3-afd1-77aa66d62a6a)

5. ### Solution description

   The application is designed to facilitate sostenible transportation. We have 2 types of profiles(drivers and passengers), that are anonymous but trazable (names that are easy to remember). Drivers can be passengers, and both profiles must be verified with the university email.

   Drivers can create _"Trips"_  in which they specify, meeting point, the destination, time limitation in which people can subscribe to the trip, the maximum number of people that can subscribe and the fee. The creation of the  _"Trips"_ generates a qr or a code that helps the driver to validate that the passenger has arrived. 

   Passengers are be able to use search through the marketplace of  _"Trips"_ with the help of filters, based on the zone they want as a destination, how full _"Trip"_, the transportation medium (car, motorcycle, bicycle) and the cost. When the passenger has decided on one  _"Trips"_ , the passenger pays the fee and goes to the meeting point.

    In the meeting point passengers and driver validate the identity with the qr code. So they can start the trip.

    At the end drivers and passengers are able to give feedback within themselves, and  drivers can block passenger if needed, so the next time the passenger does not  enter a future _"Trip"_ created by the driver.


   