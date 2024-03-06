# Objects JSON Representation
## User
```
{
    "id": int,
    "username": String,
    "password": String,
    "email": String
}
```
## Entry
```
{
    "id": int,
    "owner_id": String,
    "favorited": bool,
    "title": String,
    "body": String, 
    "datetime": Datetime,
    "mood": int,
    "lock": bool
}
```

# Authentication
## Register
```POST``` ```/api/auth/register/``` \
Example JSON payload:
```
{
    "username" : "user",
    "password" : "changeme",
    "email" : "user@example.com"
}
```
Responses
```
    "msg": "Account or email already exists!"
    "msg": "Invalid email address!"
    "msg": "Username must contain only characters and numbers!"
    "msg": "Please fill out the form!"
```


## Login
```POST``` ```/api/auth/login/```
```
{
    "username" : "user",
    "password" : "changeme"
}
```
Returns <>

## Logout 
```DELETE``` ```/api/auth/logout``` \
**Requires Access Token**\
Returns <>

## Refresh 
```POST``` ```/api/auth/refresh``` \
**Requires Refresh Token**\
Returns <>

***

# Entries
## Create Entry 
```POST``` ```/api/entries/``` \
**Requires Fresh Access Token**
```
{
    "title" : "My First Entry",
    "body" : "I'm Happy",
    "favorite" : true
}
```
Returns msg

## Edit Entry 
```PUT``` ```/api/entries/``` \
**Requires Fresh Access Token**
```
{
    "title" : "My Updated First Entry",
    "body" : "I'm Sad",
    "favorite" : false,
    "lock" : true
}
```
Returns <>

## Get Entries 
```GET``` ```/api/entries/``` \
**Requires Access Token** \
Returns list of Entries

## Delete Entry 
```DELETE``` ```/api/entries/<id>``` \
**Requires Fresh Access Token**
_id will be the entry id_ \
Returns msg

## Get Entry by Date 
```GET``` ```/api/entries/<date>``` \
**Requires Access Token**
_date will be in the format of YYYY-MM-DD_ \
Returns Entry on success, otherwise msg

***

# Search
## Get Entry by Date Range
```GET``` ```/api/search/``` \
**Requires Access Token**
```
{
    "start_date" : "YYYY-MM-DD",
    "end_date" : "YYYY-MM-DD"
}
```
Returns list of Entries