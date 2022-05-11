# Plugins

## How to use them

Lets say that you have a plugin called `security-for-spa-server` first install that module in the your SPA project.

```cmd
    npm install security-for-spa-server
```

So for example your angular project will have:

```json
  "dependencies": {
    ...
    "security-for-spa-server": "^x.x.x"
    ...
  },
```

Then create a `server-settings.json` file (if it is not created already) and inside it put:

```json
  "plugins": [{ "module": "usil-oauth" }],
```

Finally run the SPA server with `--serverSettings server-settings.json`. For example `nodeboot-spa-server dist/template-dashboard -s settings.json --serverSettings server-settings.json -p 2000 --allow-routes`

## How to create them

In principle you will need to create a javascript function that takes the express app, the server settings and a logger. Then use those 3 parameters to create any middleware that you want. For example:

```js
examplePlugin(expressApp, serverSettings, log) {
    expressApp.use('/', (req, res, next) => {
        log.info(serverSettings.message);
    })
}
```

Then to expose it in your entry file:

```js
module.exports = examplePlugin;
```
