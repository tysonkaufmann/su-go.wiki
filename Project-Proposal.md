### Name: 
Stand Up; Get Out

### Project Summary:
The importance of outdoor exercise has been of increasing concern given the current pandemic. Most people rarely stray from their homes due to fear or inconvenience and business' / schools are pivoting to a work / learn from home style environment. With these events, we have seen a sharp decline in people's daily activity. Our goal is to revitalize people's interest in the great outdoors through the use of covid safe activity, exploration, and community.

Su;Go will be a web application that encourages its users to explore the outdoors through community driven content in the form of easily viewable routes for a variety of different types of exercise - such as walking, biking, and hiking. Users of the application will be able to create different types of exercise routes to be shared on the application which will subsequently be voted upon by the community. Leading to a curated list of exercise routes.
 
To encourage use of our platform - ease of use is at the forefront of our concern. An overview map will quickly show users where routes are located in a given area, and users will be able to filter these routes by their score and type - removing less desirable or unwanted routes from view. When a user has completed a route, they can also mark routes as completed. Users on the platform will be able to customise their user profile in the form of a description and user uploaded photo. User profiles will also show users how many routes they have completed - as well as overall statistics such as distance travelled.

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
- - Front end ⇒ [React](https://reactjs.org/)
- - Logic ⇒ [NodeJs](https://nodejs.org/en/) + [ExpressJs](https://expressjs.com/)
- - DB ⇒ [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- - Map Functionality ⇒ [leaflet](https://leafletjs.com/)

### User stories for Core Features:

**User Login**
- As a user I should be able to sign up so that I can create an account
- As a user I should be able to log in using my username and password so that I can use my account
- As a user I should be able to reset my password so I may gain access to my account if I have forgotten it

**User Profile**
- As a user I should be able to edit my user profile so that I can update my information (name, description, photo) 
- As a user I should be able to view a list of my created routes so I may easily see what I have created
- As a user I should be able to view my completed routes and statistics so I can know what I have already completed

**Route Management**
- As a user I should be able to add a route so that others may participate in it
- As a user I should be able to view a route so that I may participate in it
- As a user I should be able to delete a route that I created previously if I no longer wish to have it active so other users can no longer see it
- As a user I should be able to mark a route as completed so it can be added to my account statistics

**Search / Overview Map**
- As a user I should be able to view a list of routes on the homepage after I log in
- As a user I should be able to filter routes by type, province, city
- As a user I should be able to sort routes by distance, time.  
