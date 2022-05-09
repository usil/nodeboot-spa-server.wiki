# Adding oauth2

Start your spa with `nodeboot-spa-server dist/template-dashboard -s settings.json --serverSettings server-settings.json -p 2000 --allow-routes --oauth2 | bunyan`.

## Adding Server Settings File

You need to add a `server-settings.json` file, its content wont show in the `/settings.json` endpoint. Create it with the following variables:

| Variable                                 | Description                                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `cookieMaxAge`                           | The session cookie duration in milliseconds                                                                   |
| `sessionSecret`                          | A secret fot the session                                                                                      |
| `errorPage`                              | The error page to redirect to. If it is missing it will show a json response                                  |
| `loginPage`                              | The page where the login button is at. If it is missing any access to any page will trigger the login process |
| `successPage`                            | The page where after the login is completed the server redirects to                                           |
| `publicPages`                            | Pages that do not need protection                                                                             |
| `applicationIdentifier`                  | The identifier fow the application                                                                            |
| `oauth2ClientId`                         | The client id to use the oauth2 service                                                                       |
| `oauth2BaseUrl`                          | The base URL to call the oauth2 service                                                                       |
| `oauth2AuthorizeUrl`                     | The path to the service endpoint to get the authorization url                                                 |
| `oauth2TokenUserEndpoint`                | The path to the service endpoint to get the access token                                                      |
| `oauth2RefreshTokenUrl`                  | The path to the service endpoint to refresh the access token                                                  |
| `oauth2MaxAllowedIdleTime`               | The amount of time that the users can be idle in seconds                                                      |
| `oauth2RefreshTokenBeforeExpirationTime` | How many seconds before the auth token expires the refresh token endpoint should be called                    |

JSON example:

```json
{
  "cookieMaxAge": 60000,
  "sessionSecret": "${SESSION_SECRET}",
  "errorPage": "/error",
  "loginPage": "/login",
  "successPage": "/success",
  "publicPages": [],
  "applicationIdentifier": "web1",
  "oauth2ClientId": "${OAUTH2_CLIENT_ID}",
  "oauth2BaseUrl": "${SECURITY_OAUTH2_BASE_URL}",
  "oauth2AuthorizeUrl": "${SECURITY_OAUTH2_AUTHORIZE_URL}",
  "oauth2TokenUserEndpoint": "${SECURITY_OAUTH2_TOKEN_USER_URL}",
  "oauth2RefreshTokenUrl": "${SECURITY_OAUTH2_REFRESH_TOKEN_URL}",
  "oauth2MaxAllowedIdleTime": "${SECURITY_OAUTH2_MAX_SECONDS_ALLOWED_FOR_IDLE_USER}",
  "oauth2RefreshTokenBeforeExpirationTime": "${SECURITY_OAUTH2_REFRESH_TOKEN_SECONDS_BEFORE_EXPIRATION}"
}
```

You need to add the following environment variables to replace the values with the pattern `${*}`

```text
SESSION_SECRET=secret
OAUTH2_CLIENT_ID=<>
SECURITY_OAUTH2_BASE_URL=<>
SECURITY_OAUTH2_TOKEN_USER_URL=/v1/nonspec/oauth2/auth/user
SECURITY_OAUTH2_AUTHORIZE_URL=/v1/nonspec/oauth2/authorize-url
SECURITY_OAUTH2_REFRESH_TOKEN_URL=/v1/nonspec/oauth2/token/refresh
SECURITY_OAUTH2_MAX_SECONDS_ALLOWED_FOR_IDLE_USER=1000
SECURITY_OAUTH2_REFRESH_TOKEN_SECONDS_BEFORE_EXPIRATION=360
```

`WARNING` the `oauth2RefreshTokenBeforeExpirationTime` variable should be less than the `expiresIn` value of the token.

## Added end points for oauth2

| Endpoint       | Method | Description         |
| -------------- | ------ | ------------------- |
| /oauth2/logout | GET    | Closes the session  |
| /oauth2/login  | GET    | Creates the session |
