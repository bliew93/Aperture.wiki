Routes


---
# Aperture Routes

## Frontend Routes
+ `/` - Splash Page
+ `/login`
+ `/signup`
+ `/feed` - photo feed, homepage
+ `/users/:userId` - user profile
+ `/photo/new` - upload a photo
+ `/photo/:photoId` - photo show
+ `/photo/:photoId/edit` - update a photo
---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `photo`
+ `GET /api/photo` - returns relevant photo 
+ `GET /api/photo/:id` - returns photo
+ `POST /api/photo` - creates a photo
+ `PATCH /api/photo/:id` - edit a photo
+ `DELETE /api/photo/:id` - remove a photo

### `comment`
+ `GET /api/photo/:id/comments` - returns comments for specific photo
+ `POST /api/photo/:id/comments` - creates a comment

### `follow`
+ `POST /api/follow` - follow a user
+ `DELETE /api/follow` - unfollow a user

### `session`
+ `POST /api/session/` - creates a new session with specified user
+ `DELETE /api/session/` - delete current session

