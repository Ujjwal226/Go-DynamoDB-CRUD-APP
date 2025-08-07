## CRUD Product App


This project includes a sample application that uses Amazon DynamoDB to perform CRUD operations



### Endpoints

-   HealthCheck provided
    -   Endpoint: `/health`
    -   Request: `GET` request
    -   Input: None
    -   Output: The status of the server

The Product struct is used to perform the following CRUD operations:

-   Create
    -   Endpoint: `/product`
    -   Request: `POST` request
    -   Input: Client passes in the new object's properties via JSON body
    -   Output: A new object is created in the database
-   ListOne
    -   Endpoint: `/product/{ID}`
    -   Request: `GET` request
    -   Input: Client passes in the name object to be retrieved via endpoint field
    -   Output: All the fields of the object are outputted to the console
-   ListAll
    -   Endpoint: `/product`
    -   Request: `GET` request
    -   Input: None
    -   Output: All the objects are outputted to the console
-   Delete
    -   Endpoint: `/product/{ID}`
    -   Request: `GET` request
    -   Input: Client passes in the name of the object to be deleted via endpoint field
    -   Output: Object is deleted from the database
-   Update
    -   Endpoint: `/product/{ID}`
    -   Request: `PUT` request
    -   Input: Client passes in the new object's properties via JSON body and the name of the object to be edited via JSON body
    -   Output: All the fields of the object are outputted to the console and the values of the object are edited in the database
