# CS465

## Compare and contrast the types of frontend development you used in your full stack project, including Express HTML, JavaScript, and the single-page application (SPA).
I implemented two different frontends for the project: Express and an Angular SPA. In the Express frontend, the server renders full HTML pages and sends them to the user’s browser. In the SPA frontend, the browser retrieves data from the server and renders the HTML itself. Both implementations used JavaScript. 

## Why did the backend use a NoSQL MongoDB database?
MongoDB uses JSON documents, which work well with JavaScript. This makes the database well-suited to working with frameworks used by the project.

## How is JSON different from Javascript and how does JSON tie together the frontend and backend development pieces?
JSON is a data format, while JavaScript is a programming language. JSON provides a consistent format for data transmission between frontend and backend.

## Provide instances in the full stack process when you refactored code to improve functionality and efficiencies, and name the benefits that come from reusable user interface (UI) components.
I Changed the HTML trip-card display code from a version that manually rendered each card to a loop that can dynamically render any number of cards passed to it. The benefits of this change, and reusable UI components in general, are that they remove duplicated code, making applications easier to read, more modular, and easier to maintain.

## Methods for request and retrieval necessitate various types of API testing of endpoints, in addition to the difficulties of testing with added layers of security. Explain your understanding of methods, endpoints, and security in a full stack application.
From my understanding, methods in the context are HTTP operations like GET, POST, and PUT. They determine what actions are performed on a resource.
End points are URLs that are exposed by the API. They provide the backend with a structured way to receive requests and return responses.
Security is essential to protecting both the user and the application. One of its core forms is authentication and authorization. This means a secure application takes an effort to  ensure only specific users have access to certain behaviors. In this project, JWT tokens were used to handle authentication.

## How has this course helped you in reaching your professional goals? What skills have you learned, developed, or mastered in this course to help you become a more marketable candidate in your career field?
This course helped me get much more comfortable working within larger projects (of more than 50 files). I learned to become comfortable refactoring often as I expand application structure and tracing how data moves between the frontend and backend. I also improved my overall JavaScript skills.
