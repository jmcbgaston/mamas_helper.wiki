## Technologies & Technical Challenges

Mama's Helper is a specialized task manager that breaks down a single task into its basic requirements. Given that half of all web traffic is from mobile phones, it is important to cater to both the mobile and web market. In addition, it is crucial to having your todo list easily available to view at any time. As such, Mama's Helper will be built as a mobile first app, but using media queries to make it viewable on any type of screen.

**Backend: MongoDB, Express, Node, OAuth**

MongoDB is a non-relational database that stores data in a document style on the cloud. Mama's Helper will require a users model (to store each registered user and their credentials) and a task model (to store tasks and their requirements). Express is a Node web framework that is used for creating web routes and handling HTTP requests. Node differs from JavaScript in that it is mainly used for backend development, while JavaScript is generally used for frontend development. In addition to a native authentication functionality using jsonwebtoken and Passport to authenticate the token, OAuth will be used to provide an additional way to sign up and log in. OAuth does not provide Mama's Helper with access to the user's password details.

Technical Challenges: 
* Implementing Google Suite API integration
* Implementing OAuth integration for signing up/logging in with  an existing Google, etc. account

**Frontend: React, Redux, CSS with media queries**

Since the goal is to cater to both mobile and web users, Mama's Helper will be designed in a mobile first manner. By thinking mobile first, it will be easier to adapt the content for larger screens than doing it the opposite way. Using media queries at certain breakpoints will allow Mama's Helper to be easily viewed at the smaller resolution of a phone or the larger resolution of a monitor, making it cross platform accessible. Redux will be used to keep track of the current state and to pass props to the React components.

Technical Challenges: 
* Bringing information from database up to the frontend for the user to view as tasks to do
* Cross-platform compatibility between phone and desktop users using media queries