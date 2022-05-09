# nodeboot-spa-server

Simple http server for any spa developed with react, angular, vue, etc with some few useful features. Is a smart alternative of:

- https://www.npmjs.com/package/http-server
- https://www.npmjs.com/package/serve

## Features

- server for statics assets like: index.html, main.css, etc
- **/settings.json** http endpoint ready to use to load variables at startup of spa and have one build for any environment

## Requirements

- nodejs >= 10

## Usage

If you have the result of your spa build, you just need to install this package

```cmd
npm install https://github.com/usil/nodeboot-spa-server.git
```

Add this script to you package.json

```json
"start" : "nodeboot-spa-server my-folder"
```

Where **my-folder** is the folder where your build assets are created:

- Builds for angular & vue are created in
  - dist
- Builds for react are created in
  - build

> note: since angular 12, a folder with name of project is created inside dist folder. In this case use:

```json
"start" : "nodeboot-spa-server dist/acme"
```

If you are using another framework, just set any folder that you need. This folder should be in the default workspace and at least contain the classic **index.html**

## Parameters

| parameter      | description                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| -p             | port of the server. Default 8080. Long: -port                               |
| -d             | folder with assets of build operation: index.html, etc. Long: -dir          |
| -s             | path of file with variables in json format. Long: -settings                 |
| --allow-routes | used for angular or any spa wich hits the server for html instead pure ajax |

Use `nodeboot-spa-server -h` to show the list in the shell.

Here an example for **angular** >= 12 called **acme-web**, with port 80 and allowed routes

```
"start": "nodeboot-spa-server dist/acme-web -p 80 --allow-routes",
```

## What is /settings.json ?

Read [this](https://jrichardsz.github.io/devops/just-one-build-for-spas) to understand why all the SPAs(angular, react, vue, etc) needs a build for any environment, breaking the twelve factor:

- https://12factor.net/dev-prod-parity
- https://12factor.net/config

In short, all the spas, have hardcoded the required variables inside of the minified and compressed javascript file which is created with `npm run build`:

- .env
- environment.prod.ts
- hardcoded values in constants.js, config.js

That means that if one build was tested for Q&A team, another build is required to production, because if we deploy the same build on the production environment, our spa will continue pointing to testing urls. Common solution is **build again** the spa with some variable like

- --prod
- env=prod
- .env.prod
- etc

**How we solve this?**

The settings is loaded at the start of spa, consuming an http endpoint which returns a json with your required variables. Then just expose them to the rest of your spa modules, classes, etc

This framework exposes an http endpoint ready to use at the same domain of the spa. This means that if your deploy your spa at **acme.com** your settings will be **acme.com/settings.json**.

Values are read from environment variables, exactly like [create-react-app](https://create-react-app.dev/docs/adding-custom-environment-variables/) but for general purpose.

Just export some variables with prefix: **SPA*VAR***

```cmd
export SPA_VAR_FOO=foo_value
export SPA_VAR_employeeApiBaseUrl=https://employee-api.com
```

Then in your spa, **at the beginning**, you could consume this http endpoint **/settings.json** with ajax in order to get your variables:

```
{
 "FOO" : "foo_value",
 "employeeApiBaseUrl" : "https://employee-api.com"
}
```

Then the result could be exposed to the entire spa with:

- [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- some global variable like `global._settings`
- some javascript module or class
- store or another advanced approach

For more advanced configuration, click [here](https://github.com/usil/nodeboot-spa-server/wiki/settings.json-:-file-mode)

## /settings.json at developer stage

The previous paragraphs showed how use spa server for production environment (npm run build and npm run start) but what happen in the local developer workspace?

Basically, you need to mock the settings and at the begining of your spa add something like this:

```
var settingsEndpoint;
if(url is localhost or environment is dev){
  //mocked settings
  settingsEndpoint = "http//localhost:1234/mock/settings.json"
}else{
  //real settings
  settingsEndpoint = window.location.hostname+"/settings.json"
}
```

For a more elegant way, check [this](https://github.com/usil/nodeboot-spa-server/wiki/settings.json-:-dev-mode)

## Adding oauth2

Start your spa with `nodeboot-spa-server dist/template-dashboard -s settings.json --serverSettings server-settings.json -p 2000 --allow-routes --oauth2 | bunyan`.

### Adding Server Settings File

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

### Added end points for oauth2

| Endpoint       | Method | Description         |
| -------------- | ------ | ------------------- |
| /oauth2/logout | GET    | Closes the session  |
| /oauth2/login  | GET    | Creates the session |

## License

[MIT](./LICENSE)

## Contributors

<table>
  <tbody>
    <td>
      <img src="https://avatars0.githubusercontent.com/u/3322836?s=460&v=4" width="100px;"/>
      <br />
      <label><a href="http://jrichardsz.github.io/">JRichardsz</a></label>
      <br />
    </td>
    <td>
      <img src="https://i.ibb.co/88Tp6n5/Recurso-7.png" width="100px;"/>
      <br />
      <label><a href="https://github.com/TacEtarip">Luis Huertas</a></label>
      <br />
    </td>
  </tbody>
</table>
