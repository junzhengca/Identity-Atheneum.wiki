## Application Registration Request

Application registration request takes the following format

```json
{
    "name": "YOUR_APP_NAME",
    "assertion_endpoint": "http[s]://YOUR_ENDPOINT"
}
```

## Request Login

To request a login, simply use the URL: `IA_ROOT/login?id=YOUR_APP_ID`. Once user is loggedin, they will be redirected back to your assertion endpoint with new token parameter.

## Request Logout

To logout, use the URL: `IA_ROOT/logout?callback=REDIRECT_URL`. Once user is logged out, they will be redirected to REDIRECT_URL.

## Authorization

At this moment, we only support bearer authorization with application secret key. Application secret key can be obtained from developer or admin dashboard.

To authorize, pass your secret key in the header:

```
Authorization: Bearer <YOUR KEY>
```

## Utilities

### Check current authorization status

* Method: `GET`
* Endpoint: `/api/auth_status`

Will return the application that is current authorized, alongside with authorization type:

```json
{
    "application": {
        "..."
    },
    "type": "secret_key"
}
```

### Populate an authorization token obtained from assertion

* Method: `GET`
* Endpoint: `/api/auth_tokens/:token_body`

Will return the detailed information about that token, alongside with the user.

```json
{
    "token": {
        "_id": "5bd9d82d19dc7b4cd94cc4bf",
        "tokenBody": "0e41d8d4-e0a3-4535-8ed5-496248492666",
        "userId": "5bd60cf7f7b26524519e37b3",
        "applicationId": "5bd7174c587b54878a075362",
        "createdAt": "2018-10-31T16:28:29.691Z",
        "updatedAt": "2018-10-31T16:28:29.691Z",
        "__v": 0
    },
    "user": {
        "groups": [
            "admin",
            "course.csca48f18.tutorial.tut0001",
            "course.csca48f18"
        ],
        "_id": "5bd60cf7f7b26524519e37b3",
        "username": "zhengj69",
        "idp": "utoronto",
        "attributes": {
            "..."
        },
        "createdAt": "2018-10-28T19:24:39.100Z",
        "updatedAt": "2018-10-31T16:13:38.710Z",
        "__v": 26
    }
}
```

## Courses

### Get list of courses

* Method: `GET`
* Endpoint: `/api/courses`

Will return a list of courses, alongside with list of tutorials. This endpoint will not fully populate `content` for the course, nor `content` for the tutorials.

```json
[
    {
        "_id": "5bd7f583a7cccc3c4d2e4ccd",
        "name": "course.csca48f18",
        "content": {
            "_name": "csca48f18",
            "_displayName": "Introduction to Computer Science I Fall 2018"
        },
        "tutorials": [
            {
                "_id": "5bd87b960ae0a969e25cd750",
                "name": "course.csca48f18.tutorial.tut0001",
                "content": {
                    "_name": "tut0001",
                    "_displayName": "Tutorial 0001"
                },
                "courseName": "tut0001",
                "courseDisplayName": "Tutorial 0001",
                "id": "5bd87b960ae0a969e25cd750"
            },
            {
                "_id": "5bd89e1fcd5cc29082c7fa55",
                "name": "course.csca48f18.tutorial.tut0002",
                "content": {
                    "_name": "tut0002",
                    "_displayName": "Tutorial 0002"
                },
                "courseName": "tut0002",
                "courseDisplayName": "Tutorial 0002",
                "id": "5bd89e1fcd5cc29082c7fa55"
            }
        ],
        "courseName": "csca48f18",
        "courseDisplayName": "Introduction to Computer Science I Fall 2018",
        "id": "5bd7f583a7cccc3c4d2e4ccd"
    }
]
```