# Authentication and Authorization

## Authentication
Authentication verifies a user's identity, usually by checking credentials such as a username and password. In this application, registration, login, logout, and restoring a user's session are authentication tasks.

## Authorization
Authorization decides what an authenticated user is allowed to access or do. A profile page may require authentication; a role-based admin page would additionally require authorization.

## Difference
- Authentication asks: “Who is making this request, and are they signed in?”
- Authorization asks: “May this signed-in user perform this action?”

A login check alone does not implement role or ownership permissions. Add explicit authorization checks when the application has protected resources or roles.
