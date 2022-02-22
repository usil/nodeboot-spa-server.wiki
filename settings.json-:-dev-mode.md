Follow these steps to configure a /settings.json at developer stage:

- Install the [advanced settings package](https://github.com/nodeboot/advanced-settings):

`npm install https://github.com/nodeboot/advanced-settings --save-dev`

- Add a settings.json file in the root. For more info about this file take a look at https://github.com/nodeboot/advanced-settings/blob/main/README.md. You could use syntax variable ${VAR} in this file:

```json
{
  "serviceUrl": "http://acme-api.com",
}
```

Specific configurations by framework:

- Angular 12 & 13
  - https://github.com/usil/nodeboot-spa-server/wiki/settings.json-:-dev-mode-:-angular-12