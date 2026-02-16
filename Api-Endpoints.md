## Base Path
All our endpoints will be under
* /api/v1/...

## Account 
Purpose: Create user accounts, authenticate users with JWT, and allow users to manage their own profile.
### Auth Endpoints (Public)
* POST /api/v1/auth/register \
Creates a new user account (email/username + password).
* POST /api/v1/auth/login \
Verifies credentials and returns a JWT token for accessing protected endpoints.

### Profile Endpoints (JWT Required)
* GET /api/v1/users/me \
Returns the currently logged-in user (based on JWT).
* PUT /api/v1/users/me \
Updates the logged-in user’s profile details (e.g., display name, bio, avatar URL).

## Posts
Purpose: Everything that interacts with posts belongs here.
### Basic Post Management
* POST /api/v1/posts (JWT) \
Create a post.
* GET /api/v1/posts \
View feed.
* GET /api/v1/posts/{postId} \
View single post. 
* DELETE /api/v1/posts/{postId} (JWT, owner/admin) \
Delete post.
### Post Interactions
* POST /api/v1/posts/{postId}/like (JWT) \
Used to register a like
* DELETE /api/v1/posts/{postId}/like (JWT) \
Used to remove a like
### Post Sharing and Saving
* Sharing
Rule: Sharing is done through messaging
We will include PostId in message body.
* Saving
* POST /api/v1/posts/{postId}/save \
This will be used to ADD a post to a users saves
* DELETE /api/v1/posts/{postId}/save \
This will be used to remove a post from a users saves
* GET /api/v1/users/me/saved-posts \
This will be used to get all the posts a user has saved.
### Tagging users
This will be done during Post creation \
Example request body: \
`{`\
`   "content": "Post 1",`\
`   "taggedUserIds": ["uuid1", "uuid2"]`\
`}` \
Tagged users may receive notifications.
### Categories
Purpose: This will handle categories for posts
* GET /api/v1/categories \
This will get a list of categories
* POST /api/v1/categories (admin) \
This will allow admins to create new categories
* GET /api/v1/categories/{id}/posts  \
This will get a category associated with a post \
Posts can have one or more categories.
### Stories
Purpose: Users can create/manage stories
* POST /api/v1/stories \
This will post a story for a user
* GET /api/v1/stories \
This will get all stories for anyone a user is friends with
* DELETE /api/v1/stories/{id} \
This will allow users and admins to delete stories
## Social System (friends)
Purpose: This section manages relationships between users
### Friend Requests 
* POST /api/v1/friends/requests/{userId} \
This handles how one users sends a friend request to another
* GET /api/v1/friends/requests \
This gets a list off all friends associated with a user
* POST /api/v1/friends/requests/{requestId}/accept \
This handles if a friend request is accepted
* POST /api/v1/friends/requests/{requestId}/decline \
This handles if a friend request is declined
* DELETE /api/v1/friends/{friendId} \
This handles if one user deletes a friend
* Rules: 
1. Users Cannot send duplicate requests.
2. Users Cannot send request if blocked.
### Blocking & Spam prevention
* POST /api/v1/blocks/{userId} \
This handles if one user blocks another
* DELETE /api/v1/blocks/{userId} \
This handles if one user unblocks another user
* GET /api/v1/blocks \
This gets a list of all the users a user has blocked
* POST /api/v1/reports \
This creates a new report for an account/post 
* Rules for blocking: 
1. No Messaging
2. Cannot send friend requests
3. Cannot viewing content related with a blocked account
### Clsoe friends