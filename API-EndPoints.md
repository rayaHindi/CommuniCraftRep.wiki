# POSTMAN

We have a full detailed documentation of our endpoints on postman,You can access the documentation through this [Documentation](https://documenter.getpostman.com/view/28035396/2sA35HXgCB)

# Overview of our features
## Core Features
* **Project Library:** A curated collection of craft projects ranging from beginner to
advanced, categorized by skills, materials, and group size.

* **Skill Matching:** Users create profiles showcasing their craft skills and interests,
facilitating connections with others seeking collaborators.

* **Collaborative Planning:** Integrated communication tools and project planning features
allow teams to coordinate, share ideas, and assign tasks.

* **Resource Sharing:** Users can list available materials and tools, promoting
resourcefulness and reducing individual costs.

* **Showcase and Sharing:** The platform facilitates sharing finished projects, fostering
community engagement, and inspiring others

### What did we do to achieve those features?
1.	**Project Library:**

•	The project has endpoints to retrieve projects from a database, categorized by different criteria such as status, projectID, name, users working on the project, or getting all projects

•	The backend stores project details such as name, description, skill level, materials required, and group size.

2.	**Skill Matching:**

•	Users create profiles with information about their craft skills and interests.

•	The backend has endpoints to manage user profiles, allowing users to update their skills and interests.

•	The platform uses algorithms to match users based on their skills and interests, facilitating connections with potential collaborators.

3.	**Collaborative Planning:**

•	Project planning features might include task assignment, and sharing ideas.All project members can access the shared ideas od the project in one place.

•	Backend endpoints would handle actions like creating tasks, assigning tasks to users, updating task status
 
4.	**Resource Sharing:**

•	Users could list available materials and tools they have for sharing or exchange.

•	Backend endpoints manage resources, allowing users to add, update, and delete materials and tools.

•	The platform includes search functionality to help users find specific resources they need.

5.	**Showcase and Sharing:**

•	Users would be able to share their finished projects within the platform.

***

## Additional Features
### Invitation Management APIs
These APIs allow users to send, receive, and respond to project collaboration invitations.

`sendInvitation:`

> Purpose: Sends project collaboration invitations to users based on their skillset.

`getInvitations:`

> Purpose: Retrieves all invitations for the authenticated user,when using this the isRead column will be 0 to indicate that the user have read his invitations.

`acceptInvitation:`

> Purpose: Allows users to accept a project collaboration invitation.This will also add the user to the project.

`declineInvitation:`

> Purpose: Allows users to decline a project collaboration invitation.

***
### Project Favorite List:

we provided the users with the ability to add a project they like or they wish to have it near by to a favorite list, each user have a list which they can add to or remove from.

`addToFav:`

> Purpose: user can add any project to his favorite list.

`getFavProjects:`

> Purpose: user can access the list and see all the project he added to his favorite list.

`removeFromFav:`

> Purpose: users can remove a project from the list after they added it.

***
### Emails service : 

Used for sending email notifications to users when a project status changes to 'finished'.

Implementation:
We implemented a sendEmail function that uses nodemailer to send emails. This function is then used within the projectSharing function to notify all users about finished projects.
the admin shares 

`shareProject:`

> Purpose: Notifies all users about newly finished projects.

***

### Commenting and rating projects:

CommuniCraft enables users to interact and provide community feedback through its comments and ratings system. This feature allows people to leave their thoughts on craft projects and rate them based on their experience.

**Commenting**:

`addComment:`

> Purpose: Allows users to add comments to a project.

`deleteComment:`

> purpose: allows user to be able to only delete their own comments 

Authenticated users can post comments on project pages. Each comment is associated with the user’s account and the specific project. We ensure that only logged-in users can comment to maintain the integrity of feedback and to prevent spam.

**Rating:**

`addRating:`

> Purpose: Enables users to rate a project.(users can rate each project only once.)

***
### Ordering and Sorting Materials/Tools 

CommuniCraft API provides flexible endpoints for retrieving lists of tools and materials, which can be sorted and ordered according to different criteria. This functionality is crucial for users to easily navigate and find the resources they need.

`Orderby=unit_price`

> Purpose: Retrieves a list of tools/materials sorted by unit price.

`orderBy=unit_price&sortOrder=`

> Purpose: Retrieves a list of tools/materials sorted by unit price in either ascending or descending order as specified(ASC or DESC).

`orderBy=name`

> Purpose: Retrieves a list of tools/materials sorted by name.

`orderBy=name&sortOrder=`

> Purpose: : Retrieves a list of tools/materials sorted by name in either ascending or descending alphabetical order as specified(ASC or DESC).

`orderBy=quantity_available`

> Purpose: Retrieves a list of tools/materials sorted by quantity available.

`orderBy=quantity_available&sortOrder=`

> Purpose: Retrieves a list of tools/materials sorted by quantity available in either ascending or descending order as specified(ASC or DESC).

***

## External APIs

### OpenWeatherMap API
* **Purpose:** 

Enhances the project planning process by providing real-time weather information
users can make informed decisions about scheduling and undertaking their craft projects, avoiding potential disruptions caused by adverse weather conditions

* **Endpoint:** `/weather/:cityName`

* **Usage:**

Send a GET request to `/weather/:cityName` with the city name as a parameter.

The API internally calls the OpenWeatherMap API to fetch weather data based on the city name.

* **Integration:**

The API uses the Geocoding API first to get the latitude and longitude of the city, then calls the Weather API using these coordinates.
It extracts relevant weather information such as temperature, weather description, and wind speed.
Additionally, it checks if the weather conditions are suitable for working outside.

* **Dependencies:**

 > Express.js for handling HTTP requests.

 > Axios for making HTTP requests to external APIs.

* **API Key:**

The OpenWeatherMap API requires an API key `OPENWEATHERMAP_API_KEY` for authentication.

***

### Etsy API
* **Purpose:** 

This API is used to search for craft supplies on the Etsy platform.

* **Endpoint:** `/search`

* **Usage:**

Send a GET request to `/search` with a query parameter q containing the search query.

The API internally calls the Etsy API to search for active listings matching the query.

* **Integration:**

The API requires an API key `API_KEY` to access the Etsy API.

Unfortunately, approval for the API key was not received, so the API functionality might not be operational.

* **Dependencies:**

> Express.js for handling HTTP requests.

> Axios for making HTTP requests to external APIs.
