## API Docs

You can download the full Postman collection here:
https://drive.google.com/open?id=1AMbU7wEc1lSqtQ6I165SmYj-MZFRg28C

All collections are named in the following name format:
```
Identity Atheneum-VERSION-BUILD.postman_collection.json
```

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