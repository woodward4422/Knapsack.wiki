# Knapsack
Knapsack is an intelligent trip packing planner that makes personalized clothing recommendations based off of weather conditions in the area that you will be traveling to.

## Audience
Anybody that is preparing to go on a trip will be able to reap the benefits of our packing assistant. This includes but is not limited to people visiting family across the country or adventurous individuals who want to discover the world while being well equipped with proper clothing. 

## Experience
A user opens the app when they are planning out their travel adventures but are unsure what they will need to pack. A user will fill out information that calibrates the clothing recommendations to fit their style and to keep them comfortable in their new climate.

# Technical
## Models
Recommendations: String
Temperature: Double

## Views
LoginView: This encompasses what the user will see when they initially open the app and will fill out information that will calibrate the recommendation view 

RecomendationView: This will display the Location you are traveling too with the average temperature for the time period you are traveling there for. Below this information will be a list of the clothing recommendations tailored to the user 

RecommendationTableView: This has the entire list of the recommended items for the user specifically crafted to the climate of their traveling location.

RecommendationTableViewCell: This will show the title of the clothing with a checkbox and a delete button for the item.

## Controllers
LoginViewController: This implements logic that will control and call helpers to collect and store data from the login screen 

RecommendationViewController: This will handle and display all required information to give the user personalized recommendations for their clothing 
​
## Other
API: Open Weather API to gather the average temperature in the select area that the user will be traveling to

Constants: Array of clothing recommendations that will be displayed depending on the temperature 

DecideRecommendationHelper: Weather data will be passed to this helped struct and static methods will be used to return an array of recommendation objects 

NetworkService: Takes in the Users target location and time of travel and will call the API for the area and will return the average temperature for the time period specified.

UIColorExtension: Create Custom theme colors to allow for a uniform design scheme 


​
# Weekly Milestone
## Week 4 - Usable Build
- Monday: Begin API scoping and implementation  
- Tuesday: Implement a Location Picker and collect the location coordinates to be used with the API 
- Wednesday: Implement Core Data 
- Thursday: Begin Recommendation List logic 
- Friday: Finish List Logic and begin initial User testing 
​
## Week 5 - Polish UI 
- Monday: Draw out revamped user interface via paper prototype 
- Tuesday: Implement new designs in Sketch 
- Wednsday: Get Feedback from new designs and listen for UX concerns, apply changes if needed
- Thursday: Apply new designs to applicable storyboards and modify logic and code if need be
- Friday: Finish applying new designs to storyboards and fix any bugs that arise in the transition
## Week 6 - Post MVP(Implement CoreML)
- Monday: Try to get people to break my app, also get feedback on the new UI overhaul(not trying to pull a Snapchat) 
- Tuesday: Plan a machine learning model to further enhance the calibration of recommendations based on items that a user likes 
- Wednesday: Train the model by having users continuously test the app
- Thursday and Friday: Create and finalize App Icon and functionality and develop an app description to prepare for application launch.

