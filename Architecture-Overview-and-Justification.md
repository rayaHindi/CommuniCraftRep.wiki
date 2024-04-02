In this section, we provide an overview of the layered and repository architecture employed in our project, outlining its structure, components, and the rationale behind its selection.

# Architecture Details

This pattern organizes the system into multiple layers, each responsible for specific concerns or responsibilities.

**1. Presentation Layer:**

We used ExpressJS Framework that handles HTTP requests and responses and we used Postman to test these requests.

**2. Application Layer:**

The application layer, represented by controllers, contains the business logic necessary for handling user requests and coordination interactions between different parts of the system. Controllers mediate between the presentation layer and the domain layer, processing requests and returning appropriate responses.

**3. Domain Layer:**

Includes entities such as users, projects, etc...

**4. Data Access Layer:**

The MySQL database serves as the data access layer, responsible for persisting and retrieving data from storage. SQL queries are used to interact with the database, enabling operations such as creating, reading, updating, and deleting records. The data access layer facilitates the separation of database-related concerns from the rest of the application.

# Justification
The adoption of a layered architecture in our project offers several advantages:

* **Separation of Concerns:** The architecture promotes a clear separation of concerns, with each layer responsible for distinct functionalities. This enhances maintainability and facilitates easier debugging and testing.

* **Modularity:** The modular structure allows for easy scalability and extensibility. New features or changes can be implemented within specific layers without impacting the entire application.

* **Flexibility:** By decoupling the business logic from data access operations, our architecture provides flexibility in choosing and switching between different data storage technologies (e.g., SQL databases, NoSQL databases, external APIs) without affecting the rest of the application.

* **Maintainability:** With clearly defined layers and responsibilities, the architecture enhances code maintainability. Developers can easily understand and modify specific components without affecting other parts of the application.


# Project Folders

## Controllers and Routes

* We used (Model-View-Controller) pattern, with controllers responsible for handling incoming HTTP requests.

* Routes define the endpoints and HTTP methods exposed by the application, mapping requests to corresponding controller actions.

* Controllers encapsulate the business logic, interact with the database, and generate HTTP responses.

* Organizing the backend logic into controllers and routes follows best practices for maintaining clean and modular code.

* Separating concerns between routing and business logic enhances code readability, maintainability, and scalability.

* This architecture facilitates easy addition of new endpoints and modification of existing ones, promoting agility and extensibility.
