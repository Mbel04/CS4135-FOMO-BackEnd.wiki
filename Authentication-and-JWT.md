# JWT
JWT is used so the backend can verify the user identity without storing server-side sessions. After login the client stores the token and sends it with every request to protected endpoints.

## Login Flow
* User registers or logs in with email/username + password
* Backend validates credentials
* Backend generates a JWT token and returns it to the frontend
* Frontend sends the token on requests using the Authorization header: "Authorization: Bearer <token>"

## Protected Endpoints
Any endpoint that requires a logged-in user will:
* Extract JWT token from the Authorization header
* Validate signature + expiration
* Load the user identity from the token (subject/userId/email)
* Allow/deny access based on authentication and roles (such as admin/user)

## Token Expiry
JWT tokens expire after a configured time (example: 24 hours). When expired the API returns 401 Unauthorized and the frontend should prompt the user to log in again.
Typical Response Codes:
* 200 OK for success
* 201 Created when creating a resource
* 400 Bad Request invalid input
* 401 Unauthorized missing/invalid/expired JWT
* 403 Forbidden authenticated but not allowed (e.g., trying to delete another user’s post)
* 404 Not Found resource doesn’t exist



