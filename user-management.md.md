# User Management

The Cujae LDAP Manager provides a REST API for managing users in an LDAP service. This page describes how to perform common user management tasks using the API.

## Viewing Users

To view a list of all users in the LDAP service:

1. Make a GET request to `/users`.
2. The list of all users in the LDAP service will be returned in the response body.

## Adding Users

To add a new user to the LDAP service:

1. Make a POST request to `/users`.
2. Include the user's details (e.g. username, password, email, etc.) in the request body as JSON.
3. The new user will be added to the LDAP service, and the user's details will be returned in the response body.

## Updating Users

To update an existing user in the LDAP service:

1. Make a PUT request to `/users/{userId}`, where `{userId}` is the ID of the user you want to update.
2. Include the updated user details in the request body as JSON.
3. The updated user details will be saved in the LDAP service, and the new user details will be returned in the response body.

## Deleting Users

To delete an existing user from the LDAP service:

1. Make a DELETE request to `/users/{userId}`, where `{userId}` is the ID of the user you want to delete.
2. The user will be removed from the LDAP service.

## User Search

The Cujae LDAP Manager also provides a search functionality to quickly find users based on their attributes. To search for a user:

1. Make a GET request to `/users?query={searchTerm}`, where `{searchTerm}` is the attribute value you want to search for.
2. The list of users matching the search criteria will be returned in the response body.

Note: Authentication is required for all requests that modify data (e.g. POST, PUT, DELETE). Please refer to the authentication documentation for more information.
