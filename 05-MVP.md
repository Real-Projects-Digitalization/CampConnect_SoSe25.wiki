


https://github.com/user-attachments/assets/a15dedf8-1fef-4b6c-9937-546c70fa9e71





# Guide and test scenario for the CampConnect App
Here are the login details for the test:

User: [CampConnect@mail.com]

Password: Camping!

## Home (Startseite)
After logging in, you will find yourself on the homepage. Here you will find a quick filter with which you can search for the name of a campsite, a maximum price or a city name.
There are currently 7 campsites available in the app:
1.	Campingplatz Alpenblick
•	Address: Alpenstraße, 83734 Hausham, Germany
•	City: Hausham
2.	Campingplatz Schliersee
•	Address: Westerbergstraße 27, 83727 Schliersee, Germany
•	City: Schliersee
3.	Waldcamp Tegernsee
•	Address: Waldweg 8, 83703 Gmund am Tegernsee, Germany
•	City: Gmund am Tegernsee
4.	Camp am Wank
•	Adress: Parkplatz, Wankbahnstraße 2, 82467 Garmisch-Partenkirchen, Germany
•	City: Garmisch-Partenkirchen
5.	Naturcamp Chiemsee
•	Address: Chiemseestraße 10, 83233 Bernau am Chiemsee, Germany
•	City: Bernau am Chiemsee
6.	Campingplatz Sonnenwald
•	Address: Aschheim, 85609 Aschheim, Germany
•	City: Aschheim
7.	Strandcamping Waging
•	Address: a. See 1, 83329 Waging am See, Germany
•	City: Waging am See

## Advanced search & detailed view
For a more detailed search, you can click on the filter button at the top right. This will open an extended search mask with the following categories:
* Price: Serves as a maximum value. Results are only displayed as soon as a value is entered.
* Location: Here you can search specifically for a city.
* Properties: Allows you to search for predefined keywords.

If you click on one of the offers, you will be taken to the detailed view. There you will see a picture of the current location, and a picture gallery will be added in the future. The number of available parking spaces is displayed directly below the image. Below this you will find four main categories at first glance: Electricity connection, Sanitary facilities, WLAN and Animal friendliness.
Further down is a detailed text on all of the site's facilities. The currently available pitches are then listed with their names or numbers. In future, a map of the site could be displayed here, on which the location of each pitch is marked. At the bottom of the page you will find comments from previous visitors.
## Booking Process
By clicking on a camping plot Currently 2 categories are tent and motorhome you will be taken to the payment process. Here you need to enter the arrival and departure dates and the total price will be calculated automatically. A note informs you that a booking for a maximum of 9 people is possible. (This simplified solution was chosen for the first version and will be adapted in the future).
As no real bank details are stored, clicking on ‘Pay’ simply confirms the booking in the app and saves it under the menu item ‘My trips’.
## My Travels & Reviews
In the ‘My trips’ section, you can view your bookings and write a comment about the place you have visited for other users. To publish a comment, you must give a star rating from 1 to 5.
## Explore
Under “ Explore” you can filter the campsites according to two specific properties. This method was chosen because a multi-dropdown menu was not technically feasible. You can also access the extended search mask from here at the top right.
## Profile
You have the following options in the profile:
* Edit profile: Change your personal data.
* Offer your own parking space: This function is currently only used as a test concept to show how private individuals could perhaps offer their garage or another space in the future.
* Log out: Log out of your account.

# Future and missing implementations
## 1. Number of people & price logic: Simplified approach due to technical limitations
Currently, the number of people travelling with you is only displayed via an information text (max. 9 people) instead of via a real input field or a dynamic price calculation.

Reason: Adalo does not allow complex mathematical logic with variable multipliers. An example illustrates the problem:
If a pitch costs €40 per night and one person is charged with a surcharge (e.g. 9%), you would have to calculate for several people:
→ €40 × (1 × 1.09) = €43.60
→ for 5 people = €40 × (5 × 1.09) = €218
Such calculations cannot currently be reliably realised with Adalo - therefore a fixed price per night was introduced, without automatic adjustment according to the number of people.

## 2. Filtering by date: Not realisable with Adalo logic
One of the biggest limitations is the lack of an availability check based on date. Although arrival and departure dates can be entered in the app, there is no real check as to whether the parking space is already booked for this period.

Reason: To map such a function, an availability rule would have to be created in the database for each individual day and each parking space. This would be extremely time-consuming and not scalable with Adalo. In addition, there is no real billing system that blocks booked periods - the parking space remains visible and bookable even after "payment".

## 3. Limited filter functions (no multi-dropdown possible)
The original plan was to have a multi-dropdown menu that would allow users to filter several properties at the same time (e.g. ‘Wi-Fi + pet-friendly + under €30’).
Current status: Only one criterion can be selected at a time.

Reason: Adalo does not support complex combinations of several filters at the same time. The filter logic is limited to simple OR combinations.

## 4. No real payments possible
Although the "Pay" button is available, there is currently no connection to a real payment service provider such as PayPal or Stripe.

Reason: At the time of the test, the integration of real payment systems via Adalo was theoretically possible via an API connection, but failed due to several practical hurdles. A full implementation would also have meant processing real payments via the app - an effort that went beyond the current scope of the project.

## 5. Missing site plans
Currently, only a single, static image of the campsite is displayed in the detailed view of the plots.
A more sensible solution would be a picture gallery (multi-gallery) in which several views of the campsite are shown. This should also include a clear site map as an image, on which all pitches are clearly labelled - so users could see exactly where their booked pitch is located.

Reason: The idea of integrating a gallery with a site plan only emerged at a later date. Technically, such an extension would be feasible in principle, but a subsequent change at this point would have led to unexpected errors in the app - especially after the test phase had been completed.

## 6. Limited Community functions
Users can currently submit ratings in the form of stars and comments.
However, advanced community functions such as photo uploads, responses to reviews or individual user profiles are not currently integrated.

Reason: More complex database logic and additional links would have been necessary to implement these features. In the current development phase, this would have led to instability and potential errors in the app, especially after the test phase had been completed.

# Continuous Feedback & Validation
From the very beginning of development, we continuously gathered feedback to refine and validate our app. Input came from our team, fellow students, friends, and especially our supervising professors — whose suggestions were directly implemented into the app to improve usability and overall flow.
Thanks to this iterative process, we didn’t just create a technically functioning product — we built an app shaped by real user voices. Every major improvement was grounded in practical insights and tested through real interactions.

## Key Feedback Highlights
We gathered feedback through informal user testing, direct observations, and discussions. Here are the most common points mentioned:
We collected valuable user feedback during development. The most relevant points were:
* Filter Options on Map:
 Users expressed the desire for more filtering options directly on the map, to quickly narrow down campsites based on preferences like location or available features.
* Glitches in "Discover" View:
 The early “Discover” screen felt unstable and awkward in layout. Users noted that the display looked broken or inconsistent, especially on smaller screens.
* Unclear Home Overview:
 The homepage didn't provide a clear overview at first glance. Some users were unsure where to start or what actions were available, leading to confusion during initial interaction.
* Different Pitch Types Missing:
 Users wanted more differentiation between site types — e.g., whether a listing referred to a tent pitch, campervan spot, or premium glamping area.
* Navigation Feedback:
 Selecting dates or applying filters sometimes lacked immediate feedback, making it hard for users to know whether their action had worked.
## Implementation of Feedback
All this feedback was carefully reviewed and gradually integrated into the app:
•	* The map view now features improved filtering options, allowing for a smoother discovery experience. The previously included search bar was removed, as it no longer functioned reliably and failed to return results.
* •	The homepage was redesigned with a clearer layout and improved visual hierarchy to make navigation more intuitive.
* •	Pitch types are now clearly differentiated, and icons across the app have been visually aligned for better consistency.
* •	The “Discover” view was rebuilt to be more stable, with a cleaner layout and better-organized feature categories.
* •	A date selection was added to the booking process. While we weren't entirely satisfied with its implementation, it was the most feasible solution that allowed for logical integration within the current structure.

Thanks to this ongoing loop of feedback and adjustment, the current version of the app offers a significantly improved user experience.


## Function over facade
From the outset, the focus was not on sham solutions or half-finished features, but on integrating only functions that work reliably and stably. The aim was to develop an app that offers users a genuine, well thought-out experience - instead of dazzling them with unfinished prototypes.

The result was a product that was not only technically well implemented, but also based on real user feedback - practical, comprehensible and honest. 

# Note
The trial version with all premium features has expired, which may cause certain elements to be buggy or no longer function properly. This also affects my API integration with Google Maps.

![Screenshot 2025-06-17 000923](https://github.com/user-attachments/assets/600cf79f-cf17-4199-971b-1a4949e05b19)