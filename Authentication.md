# API Login Process

The API login process allows users to authenticate themselves and gain access to protected resources. This wiki page describes how to sign in to the MMAR API server (`mmar-server`) and how to use the issued token.

The examples below assume a local installation, where the API server runs on `http://localhost:8000`. Replace it with your own URL if the server is deployed elsewhere.

## Login GUI

The login GUI of the API server can be accessed using the following URL:

http://localhost:8000/login

After signing in, the token is stored in a cookie, and you can use the API UI on http://localhost:8000/docs/.

### Default Credentials

The database is initialized with the following default administrator account:

    Username: admin
    Password: admin

Make sure that you change this password if you expose the environment in a public network (see [Changing a Password](#changing-a-password)).

## REST API Login Process

Apart from using the GUI, the API also supports a RESTful login process. The login endpoint URL is:

```bash
POST http://localhost:8000/login/signin
```

`POST http://localhost:8000/login` is an alias of the same endpoint.

### Request Headers

The following request headers should be included in the API login request:

```
Content-Type: application/json
Accept: application/json
```

### Request Body

The login request requires a JSON payload in the request body, containing the username and password. The structure of the request body should be as follows:

```json
{
  "username": "admin",
  "password": "admin"
}
```

Replace the values of "username" and "password" with the desired credentials.

### Example Request

Here is an example of how to perform the login process using cURL:

```bash
curl -X POST -H "Content-Type: application/json" -H "Accept: application/json" -d '{
  "username": "admin",
  "password": "admin"
}' http://localhost:8000/login/signin
```

### Response

On successful authentication, the API responds with `200` and the signed token as a JSON string in the response body. It also sets the token in an `httpOnly` cookie called `authcookie`, which the browser sends automatically with later requests.

Wrong credentials are answered with `401`. Failed attempts are rate limited per client address: after `LOGIN_RATE_LIMIT` failed attempts (default: 10) within `LOGIN_RATE_LIMIT_WINDOW_MS` (default: 15 minutes), further attempts are answered with `429`. Successful sign-ins do not count against the limit.

### Using the Token

For requests to protected resources, send the token in the `Authorization` header with the `Bearer` scheme:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwidXVpZCI6ImZmODkyMTM4LTc3ZTAtNDdmZS1hMzIzLTNmZTBlMWJmMDI0MCIsImlzQWRtaW4iOnRydWUsImlhdCI6MTc1OTIxNjAwMCwiZXhwIjoxNzU5MjQ0ODAwfQ.<signature>
```

If no `Authorization` header is present, the server falls back to the `authcookie` cookie. The header takes precedence when both are sent. This is how the Metamodeling Client and the Modeling Client authenticate: they store the token after signing in and send it as a bearer token.

For example, to sign in and read all scene types with cURL:

```bash
TOKEN=$(curl -s -X POST -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' \
  http://localhost:8000/login/signin | sed 's/^"//;s/"$//')

curl -H "Authorization: Bearer $TOKEN" http://localhost:8000/metamodel/sceneTypes
```

A request without a valid token is answered with `401` and one of the messages `No token provided`, `Invalid token` or `Token expired`.

### Token Content

The token is a JSON web token signed with HS256 and the server's `JWT_SECRET`. Its payload has the following format and content:

```json
{
  "username": "admin",
  "uuid": "ff892138-77e0-47fe-a323-3fe0e1bf0240",
  "isAdmin": true,
  "iat": 1759216000,
  "exp": 1759244800
}
```

1. The "username" field contains the username of the authenticated user.
2. The "uuid" field represents a unique identifier for the user.
3. The "isAdmin" field indicates whether the user was an administrator **when the token was issued**. It is informational only: the server checks administrator rights against the database on every request, so revoking them takes effect immediately.
4. The "iat" field specifies the token's issued at time, and the "exp" field denotes the token's expiration time.

The validity time of the token is set with `TOKEN_EXPIRE_TIME` in the `.env` file of `mmar-server` (default: `8h`). The `authcookie` cookie expires together with the token. There is no revocation list, so a token stays valid until it expires, even after signing out.

### Signing Out

```bash
GET http://localhost:8000/login/signout
```

This clears the `authcookie` cookie and redirects to the login page. A token that has already been copied elsewhere (e.g., into a client) stays valid until it expires.

## Administrators

A user is an administrator if they are a member of any user group flagged with `is_administrator`. The database creates a group named `administrators` with this flag, and the `admin` account belongs to it. Administrator rights can therefore be granted or revoked by adding users to, or removing them from, such a group through the user group API (`/userGroups`).

## User Creation

Only administrators can create users. There is no public sign-up. To create a user, send a signed-in administrator's token to the signup endpoint:

```bash
curl -X POST -H "Content-Type: application/json" -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" -d '{
  "username": "test2",
  "password": "test2"
}' http://localhost:8000/login/signup
```

The API responds with:
- `201` and the created user on success,
- `401` if no valid token was sent,
- `403` if the caller is not an administrator,
- `409` if the username already exists.

Users can also be managed through the `/users` endpoints (see http://localhost:8000/docs/).

## Changing a Password

Users can change their own password without being signed in, by supplying their current password:

```bash
curl -X POST -H "Content-Type: application/json" -H "Accept: application/json" -d '{
  "username": "admin",
  "current_password": "admin",
  "new_password": "<your new password>"
}' http://localhost:8000/login/password
```

The API responds with `200` and the user (without the password) on success, `400` if a field is missing or the new password is too long, and `401` if the username or current password is wrong. This endpoint shares the rate limit of the sign-in endpoint.

## Sync Server

The sync server (`mmar-sync-server`), which provides real-time collaboration in the Modeling Client, uses the same tokens. Clients connect to it with:

```
ws://localhost:8060/<sceneInstanceUuid>?token=<jwt>
```

The sync server verifies the token itself with its own `JWT_SECRET`, which therefore has to be identical to the `JWT_SECRET` of the API server. It asks the API server for the user's access level on the scene instance, and re-checks it regularly while the connection is open. A connection with an invalid token is closed with code `4401`, and one without access to the scene instance with code `4403`.

## Conclusion

To use the API, sign in either with the login GUI or with a POST request to the `/login/signin` endpoint. The API returns a token and also stores it in the `authcookie` cookie. Send it as an `Authorization: Bearer` header with subsequent requests to protected resources, or rely on the cookie in the browser.
