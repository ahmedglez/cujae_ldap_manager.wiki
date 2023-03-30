# Cujae LDAP Manager API Documentation

Welcome to the Cujae LDAP Manager API documentation. This page provides an overview of the available endpoints and how to use them.

## Authentication

All endpoints that modify data (e.g. POST, PUT, DELETE) require authentication. Authentication is done using a JSON Web Token (JWT), which must be included in the `Authorization` header of the request. To obtain a JWT, send a POST request to `/auth/login` with valid credentials (username and password) in the request body. The response will include a JWT, which must be included in subsequent requests to modify data.

## Endpoints

### Users

- `GET /users`: Returns a list of all users in the LDAP service.
- `POST /users`: Adds a new user to the LDAP service. Requires a JSON object in the request body containing the user's details (e.g. username, email, etc.).
- `GET /users/:userId`: Returns the details of the user with the specified ID.
- `PUT /users/:userId`: Updates the details of the user with the specified ID. Requires a JSON object in the request body containing the updated user details.
- `DELETE /users/:userId`: Deletes the user with the specified ID.

### Groups

- `GET /groups`: Returns a list of all groups in the LDAP service.
- `POST /groups`: Adds a new group to the LDAP service. Requires a JSON object in the request body containing the group's details (e.g. group name, description, etc.).
- `GET /groups/:groupId`: Returns the details of the group with the specified ID.
- `PUT /groups/:groupId`: Updates the details of the group with the specified ID. Requires a JSON object in the request body containing the updated group details.
- `DELETE /groups/:groupId`: Deletes the group with the specified ID.
- `PUT /groups/:groupId/users/:userId`: Adds the user with the specified ID to the group with the specified ID.
- `DELETE /groups/:groupId/users/:userId`: Removes the user with the specified ID from the group with the specified ID.

### Authentication

- `POST /auth/login`: Authenticates the user and returns a JSON Web Token (JWT) to use for subsequent requests that modify data.

## Error Handling

The API will return appropriate HTTP status codes and error messages for invalid requests or errors on the server side. The error response will be in JSON format and will include an error message describing the problem.

## Versioning

The API is versioned using URL paths. The current version is `v1`. All endpoints are under the `/api/v1` path.

## Conclusion

That concludes the overview of the Cujae LDAP Manager API documentation. If you have any questions or issues, please refer to the documentation or contact the support team.
