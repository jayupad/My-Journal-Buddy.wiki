# Authentication

## Register ```/api/auth/register/``` [POST] 
Example JSON payload:
```
{
    "username" : "user",
    "password" : "changeme",
    "email" : "user@example.com"
}
```
Returns <>

## Login ```/api/auth/login/"``` [POST]
```
{
    "username" : "user",
    "password" : "changeme"
}
```
Returns <>

## Logout ```/api/auth/logout``` [DELETE]
**Requires Access Token**\
Returns <>

## Refresh ```/api/auth/refresh``` [POST]
**Requires Refresh Token**\
Returns <>

# Entries

## Create Entry ```/api/entries/``` [POST]
**Requires Fresh Access Token**
```
{
    "title" : "My First Entry",
    "body" : "I'm Happy",
    "favorite" : true
}
```
Returns <>

## Edit Entry ```/api/entries/``` [PUT]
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

## Get Entries ```/api/entries/``` [GET]
**Requires Access Token**
Returns <>

## Delete Entry ```/api/entries/<id>``` [DELETE]
**Requires Fresh Access Token**
_id will be the entry id_
Returns <>

## Get Entry by Date ```/api/entries/<date>``` [GET]
**Requires Access Token**
_date will be in the format of YYYY-MM-DD_
Returns <>

# Search

## Get Entry by Date Range ```/api/search/``` [GET]
**Requires Access Token**
```
{
    "start_date" : "YYYY-MM-DD",
    "end_date" : "YYYY-MM-DD"
}
```
Returns <>