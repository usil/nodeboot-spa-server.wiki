# Instead of prefix your variables with **SPA*VAR***, inspired on the [java spring boot framework](https://stackoverflow.com/a/35535138/3957754), you could create a **settings.json** file at the root with these values:

```json
{
  "foo": "bar",
  "employeeApiBaseUrl": "${EMPLOYEE_API_BASE_URL}"
}
```

Just ensure that that variable exist before the start of server:

```txt
#linux
export EMPLOYEE_API_BASE_URL=https://employee-api.com

#windows
set EMPLOYEE_API_BASE_URL=https://employee-api.com
```

Add the **-s settings.json** parameter:

```txt
"start": "nodeboot-spa-server dist -s settings.json -p 8080 --allow-routes",
```

When you start the app with `npm run start` you will have the **/settings.json** ready to use a the entrypoint of your spa:

```json
{
  "foo": "bar",
  "employeeApiBaseUrl": "https://employee-api.com"
}
```
