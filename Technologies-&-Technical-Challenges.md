## Technologies & Technical Challenges

Mama's Helper is a specialized task manager that breaks down a single task into its basic requirements. Given that half of all web traffic is from mobile phones, it is important to cater to both the mobile and web market. In addition, it is crucial to having your todo list easily available to view at any time. As such, Mama's Helper will be built as a mobile first app, in addition to having a web application.

**Backend: MongoDB, Express, Node**

MongoDB is a non-relational database that stores data in a document style on the cloud. Mama's Helper will require a users model (to store each registered user and their credentials) and a task model (to store tasks and their requirements). Express is a Node web framework that is used for creating web routes and handling HTTP requests. Node differs from JavaScript in that it is mainly used for backend development, while JavaScript is generally used for frontend development.

Technical Challenges: 
* Implementing Amazon API and Facebook/Gmail integration

**Frontend: React Native, React, Redux**

Since the goal is to create both mobile and web apps, it is important to use technologies that can share code between the two platforms. React Native allow developers to create cross platform apps, by reusing components that can work on all platforms. It is important to start with React Native because it can scale from Android/iOS to the web browser. Then, adding React on top of React Native can allow for more complex tasks. Redux will be used to keep track of the current state and to pass props to the React components.

Technical Challenges: 
* Bringing information from database up to the frontend for the user to view as tasks to do
* Cross-platform compatibility between android/iOS and desktop browsers