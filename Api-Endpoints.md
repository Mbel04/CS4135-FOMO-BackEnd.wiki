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
Updates the logged-in user’s profile details. \
Example request body: \
`{`\
`   "username": "michael.beletsky",`\
`   "bio": "Studys at University of Limerick"`\
`}` \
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
### Close friends
* POST /api/v1/close-friends/{userId} \
This will handle adding a user (Who is already friends with the current user) as a close friend
* DELETE /api/v1/close-friends/{userId} \
This will handle removing someone as a close friend
* GET /api/v1/close-friends \
This will get a list of all users that are close friends with the user
### Verified
Purpose: Admins can verify if a user is who they say they are
* POST /api/v1/admin/users/{userId}/verify \
This will handle when a admin confirms a users identity 
* POST /api/v1/admin/users/{userId}/unverify \
This will handle when an admin needs to unverify a user 
## Messaging
### Direct Messages
* POST /api/v1/conversations/direct/{userId} (JWT)
This will handle creating a message thread with a specific user \
Note: If either user has blocked the other we must return a 403 Forbidden
* GET /api/v1/conversations (JWT) \
This will return all direct conversations for the logged-in user.
* GET /api/v1/conversations/{conversationId}/messages (JWT) \
This returns messages in a conversation. 
* POST /api/v1/conversations/{conversationId}/messages (JWT) \
This handles when a user sends a message \
Example request body: \
`{`\
`   "Sent_to_userId": "uuid2",`\
`   "taggedUserIds": ["uuid2"],`\
`   "sharedPostId": "postId1",`\
`   "message_content": {sharedPostId} + "Look at this!" + {taggedUserIds[0]}`\
`}` \
Note: If there is no messages between the 2 users we must call the endpoint mentioned earlier (POST /api/v1/conversations/direct/{userId})
* GET /api/v1/messages/{userId} (JWT) \
Returns the message thread between the logged-in user and the specified user.
* POST /api/v1/conversations/{conversationId}/read (JWT) \
This handles marking a message as read for messages
### Group chats
* POST /api/v1/groupchats (JWT) \
This will handle when a user creates a group chat with multiple users \
Example request body: \
`{`\
`  "name": "CS4135 Project",`\
`  "memberIds": ["uuid1","uuid2","uuid3","uuid4"]`\
`  "initial_message": true,`\
`  "message_content": "Hi guys"`\
`}` \
* GET /api/v1/groupchats (JWT) \
This returns a list of all groupchats a user has 
* GET /api/v1/groupchats/{groupId}/messages (JWT)
This returns all the messages sent within a groupchat
* POST /api/v1/groupchats/{groupId}/messages (JWT) \
This handles when a user sends a message into a groupchat \
Example request body: \
`{`\
`  "groupId": "group1",`\
`  "memberIds": ["uuid1","uuid2","uuid3","uuid4"]`\
`  "taggedUserIds": ["uuid3"]`\
`  "sharedPostId": "",`\
`  "message_content": "Yes I agree with " + {taggedUserIds[0]}`\
`}` \
* POST /api/v1/groupchats/{groupId}/members/add/{userid} (JWT) \
This will handle adding a user into an already existing group chat \
Note: Anyone can add people to a group chat and we must not be able to add duplicates
* DELETE /api/v1/groupchats/{groupId}/members/{userId} (JWT) \
This will handle removing a member from a group chat \
Note: anyone can remove anyone from a groupchat
* POST /api/v1/groupchats/{groupId}/leave (JWT) \
This will handle when a user leaves a group chat
* PUT /api/v1/groupchats/{groupId} \
This will handle updating a groupchat name\
Example request body: \
`{`\
`  "groupId": "group1",`\
`  "old_name": "CS4134 Project",`\
`  "new_name": "CS4135 Project"`
`}` \
## Notifications
Notifications will be triggered automatically by backend events
* GET /api/v1/notifications (JWT) \
This gets a list of notifications for a user
* POST /api/v1/notifications/{notificationId}/read (JWT) \
This marks when a notification has been marked as read
* POST /api/v1/notifications/read-all (JWT) \
This marks all unread notifications as read
* Delete /api/v1/notifications/{notificationId} (JWT)
This handles when a user wants to delete a notification
* PUT /api/v1/notifications/settings (JWT)
This handles when a user updates their preferred notifications
Example request body: \
`{`\
`  "Likes": true,`\
`  "Friend requests": true,`\
`  "Tag": true,`\
`  "Messages": true,`\
`  "Stories": true,`\
`}` \
Note: We need to call this when a user first creates an account or anytime they update their preferences
## Search
* GET /api/v1/search/users?q={userName} \
This will handle when a user searches for another user 
* GET /api/v1/search/posts?q={categoryName} \
This will handle when a user searches for posts with a specific category
## Admin Endpoints
* GET /api/v1/admin/reports (JWT) \
This gets a list of all current reports for an admin to see
* POST /api/v1/admin/reports/{id}/resolve (JWT) \
This marks a report as resolved 
* POST /api/v1/admin/users/{userId}/ban (JWT) \
This will handle banning a user 
* POST /api/v1/admin/users/{userId}/unban (JWT) \
This will handle unbanning a user
* DELETE /api/v1/admin/users/{userId}
This will handle deletion of a specific user

