Public API for interfacing w/ Network_Server:
(Post/Patch/Get/Delete via HTTP, Posts are JSON Objects)
* Create Post
* Get Post
* List Post
* Add Follower (default: This server. Override-able)
* Remove Follower
* Reset Password (MUST be encrypted and SALT)


Login (stored as token on client software)
    Many Tokens to many clients

Users generate INVITE tokens
    Registration

* Invite
* Register User