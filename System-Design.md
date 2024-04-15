* R - Requirements
* A - High level Architecture
* D - Data Model ( Client )
* I - API Model
* O - Optimization / Performance

### EXAMPLE - FACEBOOK NEWSFEED

## 1. 10% - Functional & Non functional requirements

### Functional Requirements
1. Feed that displays a list of items
1. Feed item can include comments
1. user post type
1. should support infinit scroll

### Non Functional Requirements

1. Mobile friendly
1. Offline access - No need to work offline but nice to access data
1. a11y friendly
1. internationalization
1. performant
1. napkin-math expected volume - 50,000 users on a weekly basis ( DataDog - observability toolreal time monitoring error rates, performance metrics, logs )

## 2. High level Architecture( 10- 15% )

### Start with a simple UI design ( components, layout )
> * Header
> * create post composer
> * submit button
> * post with image, name, date
> * multiple posts..

###  design the component architecture - high level design
> * Server to communicate with client
> * index.js -> app entry file
> * index.js talks to the API and it returns JSON data
> * index.js sends data to controller, controller - brings in data from API - manipulating, parsing it, so it could be stored in Data Model (store)
> * Data model will send it to view layer
> * View layer will in turn send updates to controller - MVC pattern

### discuss the design patterns you want to use & why
How MVC is Used in Frontend Applications:

> ### Model:
> * The model represents the data and business logic of the application. It deals with data manipulation, validation, and storage. Models are responsible for fetching and updating data from the backend or database
> * In frontend applications, models represent data structures, API interactions, and state management. They encapsulate data and provide methods for fetching, updating, and managing data.
> * For example, `in a React application, Redux or Context API can serve as the model layer` to manage application state and handle data flow.
> ### View:
> * The view represents the user interface (UI) of the application. It displays data to the user and handles user interactions such as clicks, inputs, and gestures. Views are responsible for presenting data in a visually appealing and interactive manner.
> * Views in frontend applications are responsible for rendering UI components, displaying data, and handling user interactions.
> * In frameworks like React, Vue.js, or Angular,` components serve as views.`They receive data from models or state management systems and render UI elements accordingly.
> ### Controller:
> * The controller acts as an intermediary between the model and the view. It handles user inputs, processes requests, and updates the model or view accordingly. Controllers contain application logic and orchestrate the flow of data and actions.
> * In frontend applications, controllers are often replaced or complemented by routers and state management libraries.
> * Routers handle routing and navigation between different views/components based on user interactions or URL changes.
> * State management libraries (e.g., Redux, MobX, VueX) act as controllers by managing application state, handling actions, and updating views/components.

### explain how the data will flow
### explain how interactions will work

## Data Model ( Client )





