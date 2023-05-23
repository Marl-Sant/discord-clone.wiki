# Users
* Create a user account for login
* Demo User account to sample the usage of the site
* Without having a registered account or not being authorized by logging into your account will not allow the user to use the site

# Servers (FULL CRUD)
* Logged in users will be able to join servers to read their content or leave the server if they no longer want to be apart of it
* Only the logged in user that created the server will be allow to update or delete the server

# Channels (FULL CRUD)
* Logged in users that have joined the server that the channel is apart of can view it's content
* Logged in users that created the server the channel is apart of can create a new channel, update an existing channel, or delete the channel from their server

# Channel messages (PARTIAL CRUD)
* Logged in users are able to create a message, update their message, or delete their message
* All other logged in users will be able to view messages that others have created

# Direct Messages (PARTIAL CRUD)
* Logged in users are able to create a message, update their message, or delete their message that they send directly to other users
* Logged in users that receive messages will be able to view the content

# Friends (PARTIAL CRUD)
* Logged in users are able to add other logged in users to their friends list or remove them