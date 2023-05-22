# Session

## Sign In

* Method: POST
* URL: /api/session

* Headers: 
* Content-Type: application/json

* Body:

```json
{
"Credentials" : "metal.chopstick@gmail.com",
"Password" : "secretpassword"
}
```

## Sign Out

* Method: DELETE
* URL: /api/session
* Body: none

# Users

## Sign up

* Method: POST
* URL: /api/users

* Headers:
* Content-Type: application/json

* Body:

```json
{
"name" : "Karen Frumphynance",
"username" : "Shablam1991",
"email" : "metal.chopstick@gmail.com",
"password" : "secretpassword",
"avatar" : "image url",
"birthdate" : "01/02/1990",
}
```
## Get all users

* Method: GET
* URL: /api/users
* Body: none

## Get a user

* Method: GET
* URL: /api/users/:id
* Body: none

## Get user's friends

* Method: GET
* URL: /api/users/:id/friends
* Body: none

## Get details about user's friend

* Method: GET
* URL: /api/users/:id/friends/:id
* Body: none

# Messages

## Send a Message in a channel

* Method: POST
* URL: /api/servers/:id/channel/:id
* Body: 

```json
{
"content" : "Hows it going everyone?"
}
```

## Send a Message to another User

* Method: POST
* URL: /api/users/:id/friends/:id/messages
* Body: 
```json
{
"content" : "Hows it going?"
}
```

# Friends

## Add a friend

* Method: POST
* URL: /api/users/:id/friends
* Body: 
```json
{
"user2" : "user2_id"
}
```

## Get all friends

* Method: GET
* URL: /api/users/:id/friends
* Body: none

## Delete a friend

* Method: DELETE
* URL: /api/users/:id/friends/:id
* Body: none

# Servers

## Get all servers

* Method: GET
* URL: /api/servers
* Body: none

## Get one server

* Method: GET
* URL: /api/servers/:id
* Body: none

## Create a server

* Method: POST
* URL: /api/servers
* Body:

```json
{
"name" : "Werkroom"
"description" : "Something super witty"
"icon" : "image url"
}
```

## Update a server

* Method: PUT
* URL: /api/servers/:id
* Body:

```json
{
"name" : "Werkroom"
"description" : "Something less witty, but still good"
"icon" : "image url"
}
```

## Delete a server

* Method: DELETE
* URL: /api/servers/:id
* Body: none

# Channels

## Get all channels

* Method: GET
* URL: /api/servers/:id/channels
* Body: none

## Get a channel

* Method: GET
* URL: /api/servers/:id/channels/:id
* Body: none

## Create a channel

* Method: POST
* URL: /api/servers/:id/channels
* Body:
 
```json
{
"name" : "Illusion Lounge"
"topic" : "General"
"icon" : "image url"
}
```

## Update a channel

* Method: PUT
* URL: /api/servers/:id/channels/:id
* Body:
 
```json
{
"name" : "Illusion Lounge"
"topic" : "Less general"
"icon" : "image url"
}
```

## Delete a channel

* Method: DELETE
* URL: /api/servers/:id/channels/:id
* Body: none