### Name: 
Stand Up; Get Out

### Project Summary:
The importance of outdoor exercise has been of increasing concern given the current pandemic. Most people rarely stray from their homes due to fear or inconvenience and business' / schools are pivoting to a work / learn from home style environment. With these events, we have seen a sharp decline in people's daily activity. Our goal is to revitalize people's interest in the great outdoors through the use of covid-19 safe activity, exploration, and community.

Su;Go will be a web application that encourages its users to explore the outdoors through community driven content in the form of easily viewable routes for a variety of different types of exercise - such as walking, biking, and hiking. Users of the application will be able to create different types of exercise routes to be shared on the application which will subsequently be voted upon by the community. Leading to a curated list of exercise routes. Users will then be able to plan their outdoor exercise beforehand, by using search criteria and filters to view their desired routes. To ensure safety of users on our application, activity data will be easily viewable to users showing current traffic in an area or on a route. This will allow users to make an informed decision if they would instead like to pursue a less active route.
 
To encourage use of our platform - ease of use is at the forefront of our concern. An overview map will quickly show users where routes are located in a given area, and users will be able to filter these routes by their score and type - removing less desirable or unwanted routes from view. When a user has completed a route, they can also mark routes as completed. Users on the platform will be able to customize their user profile in the form of a description and user uploaded photo. User profiles will also show users how many routes they have completed - as well as overall statistics such as distance travelled.

We hope that our application can inspire the community to stand up, and get out.

### Core Features:

**User Login**
- Users will be able to sign up for an account and log into the application. Includes a "forgot password" functionality.

**User Profile**
- Customizable user profile showing the user their account statistics.

**Route Management**
- Functionality for creating / deleting / viewing user created routes.

**Search / Overview Map**
- Home page allowing for filtering of available routes and easy route selection and viewing.

### Technique / Framework:
- Web Application using a [MERN Stack](https://www.mongodb.com/mern-stack)
  - Front end ⇒ [React](https://reactjs.org/)
  - Logic ⇒ [NodeJs](https://nodejs.org/en/) + [ExpressJs](https://expressjs.com/)
  - DB ⇒ [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
  - Map Functionality ⇒ [leaflet](https://leafletjs.com/)

### User stories for Core Features:

**User Login**
- As a user, I should be able to sign up so that I may create an account
- As a user, I should be able to log in using my username and password so that I may access my account
- As a user, I should be able to reset my password if I have forgotten it so that I may be able to login to my account
- As a user, I should be able to logout of the application so that I may restrict others from using my account

**User Profile**
- As a user, I should be able to edit my user profile so that I may add or update my information (name, description, photo)  
- As a user, I should be able to view a list of my created routes so that I may easily see what I have created
- As a user, I should be able to view my completed routes so that I may be able to track my progress

**Route Management**
- As a user, I should be able to add a route to the platform so that others may participate in it
- As a user, I should be able to view a route on the platform so that I may participate in it
- As a user, I should be able to delete a route that I created previously so other users can no longer see it
- As a user, I should be able to start and end a route so others may be informed on how active a route is
- As a user, I should be able to view current traffic so that I may see how active a route is

**Search / Overview Map**
- As a user, I should be able to view a list of routes on a map so that I may easily see what routes exist in a given area
- As a user, I should be able view and filter routes by their identifiable criteria so that I may easily find a route I want to take
- As a user, I should be able to sort routes by distance, time, and traffic so that I may be able to get more preferred routes

