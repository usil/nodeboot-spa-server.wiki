## Mode Pro

**src/setupProxy.js**
```
const path = require("path");
const EnvSettings = require("advanced-settings").EnvSettings;
const envSettings = new EnvSettings();

module.exports = function (app) {
    app.get('/settings.json', function(req, res) {
        let settings = envSettings.loadJsonFileSync(path.join(process.cwd(), "src", "appsettings.json"));
        return res.json(settings);
      });
}
```

**src/index.js**

```
import axios from "axios";
import { createRoot } from 'react-dom/client';
import React from "react";
import App from "./App";
import "./index.css";
import "bootstrap/dist/css/bootstrap.css";

axios.get("./settings.json").then(response => response.data)
.then((data) => {
  console.log("settings:", JSON.stringify(data))
  localStorage.setItem('settings', JSON.stringify(data));
  const container = document.getElementById('root');
  const root = createRoot(container); 
  root.render(<App />);
});
```

## Mode #2

```
const EnvSettings = require("advanced-settings").EnvSettings;
const envSettings = new EnvSettings();
var express = require('express');
var app = express();
var port = process.env.PORT || 5000;
var cors = require('cors');
var path = require('path');


app.use(cors());

app.get('/settings.json', function(req, res) {
  let settings = envSettings.loadJsonFileSync(path.join(process.cwd(), "src", "appsettings.json"));
  return res.json(settings);
});

app.listen(port);

console.log(`ready at ${port}`)
```

```
import axios from "axios";
import { createRoot } from 'react-dom/client';
import React from "react";
import App from "./App";
import "./index.css";
import "bootstrap/dist/css/bootstrap.css";

var settingsFullUrl;
if(process.env.NODE_ENV==="production"){
    settingsFullUrl = "./settings.json"
}else{
    if(!process.env.REACT_APP_DEV_SETTINGS_BASE_URL){
      console.log("REACT_APP_DEV_SETTINGS_BASE_URL variable is required in dev mode")
    }else{
      settingsFullUrl = `${process.env.REACT_APP_DEV_SETTINGS_BASE_URL}/settings.json`
    }
}
console.log("settings url:", settingsFullUrl);

axios.get(settingsFullUrl).then(response => response.data)
.then((data) => {
  console.log("settings:", JSON.stringify(data))
  localStorage.setItem('settings', JSON.stringify(data));
  const container = document.getElementById('root');
  const root = createRoot(container); 
  root.render(<App />);
});
```


