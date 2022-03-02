## HySDS UI Authentication with OAuth2 Authorization Code Grant with the PKCE (Proof Key for Code Exchange) 

This code sample was created based on the HySDS UI source code available at https://github.com/hysds/hysds_ui .

Few additional features were implemented to enable authentication, to demonstrate this as a reference implementation 
to use OAuth2 Authorization Code Grant with the PKCE (Proof Key for Code Exchange) in React.JS based Unity UI applications.

## Background

Previously the OAuth 2.0 Implicit Grant was widely used in many Single Page Applications (SPA) such as React.JS applications.
However, now it is not recommended to  use Implicit Grant with SPA (https://oauth.net/2/grant-types/implicit/). 
Public clients such as native apps and JavaScript apps should now use the authorization code flow with the PKCE extension instead.

This code sample implements Auth 2.0 Authorization Code Grant with the PKCE based on following references.
- [RFC7636 - Proof Key for Code Exchange by OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636) - By Internet Engineering Task Force (IETF)
- [Setup an OAuth2 PKCE flow for a React.JS application](https://rmannibucau.metawerx.net/react-oauth2-pkce-flow-setup.html) - By Romain Manni-Bucau
- [react-oauth2-pkce library](https://github.com/gardner/react-oauth2-pkce) - By Gardner Bickford
- [OAuth 2.0: Authorization Code Grant Flow with PKCE for Web Applications By Example](https://codeburst.io/oauth-2-0-authorization-code-grant-flow-with-pkce-for-web-applications-by-example-4dbcc089e805) - By John Tucker
- [Sample code related with the above article](https://github.com/larkintuckerllc/todosrus-fe/tree/cognito) - By John Tucker


## Pre-Requisites

- Node (>=6 & < 13) installed on machine
- npm installed

## Update config file

Update the following settings to match with your setup. 

```js
// config/index.js

// Mozart's Rest API
exports.MOZART_REST_API_BASE = "https://zr28r3w7g7.execute-api.us-east-2.amazonaws.com/dev/mozart_rest_api";

// Cognito configs
exports.REACT_APP_LOGOUT_URL = "http://localhost:8080/logout";
exports.REACT_APP_AUTH_CLIENT_ID = "Add Cognito client ID here";
exports.REACT_APP_AUTH_REDIRECT_URI = "http://localhost:8080";
exports.REACT_APP_AUTH_PROVIDER_URL = "https://unity-cs-sample-user-pool.auth.us-east-2.amazoncognito.com/oauth2";

```

## Building and Running application locally

```bash
# install nodejs dependencies
npm install

# builds and compiles to dist/index.js
npm run build

# run application in development mode with hot-reloading
npm start

# run application in "production mode"
npm run prod
```

## Dockerizing React Application

- uses nginx as a webserver to serve application as a static file

```bash
# Building the docker image
docker build . -t hysds_ui:latest

# Running image
docker run -p 8080:80 hysds_ui:latest
```


## Code Changes Made to the Existing HySDS UI  

1. Added a new 'src/App.js' file with following contents.

```js
import React from "react";
import Routes from "./pages/Routes/index.jsx";
import { Provider } from "react-redux";
import store from "./redux/store";
function App() {
  return (
      <Provider store={store}>
        <Routes/>
      </Provider>
  );
}
export default App;

```

2. Updated the 'src/index.js' file as follows.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import SecuredApp from './SecuredApp';

ReactDOM.render(<SecuredApp />, document.getElementById('app'));

```