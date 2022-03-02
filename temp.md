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

## Create config file

```bash
# create config file (if developing locally)
cp src/config/index.local-development.template.js src/config/index.js
```

set your Elasticsearch host:port + indices/aliases

```js
// config/index.js
exports.GRQ_ES_URL = "http://localhost:9200";
exports.GRQ_ES_INDICES = "grq";
.
.
.
exports.MOZART_ES_URL = "http://localhost:9998";
exports.MOZART_ES_INDICES = "job_status";
```

## Creating Tosca + Figaro config file(s)

both the `figaro` and `tosca` views in `hysds_ui` have their own configuration files to customize what the end users can see

- filters in the sidebar
- fields returned from `elasticsearch`
- columns in the table view

you can copy it straight to `src/config` or `symlink` it from another directory

```bash
cp src/config/figaro.template.js src/config/figaro.js
cp src/config/tosca.template.js src/config/tosca.js
```

<b>NOTE:</b> when adding a new filter to the sidebar make sure to add it (`componentId`) to both `exports.FILTERS` and `exports.QUERY_LOGIC`:

```js
// config/figaro.js or config/tosca.js

exports.FILTERS = [
  ...
  {
    componentId: "foo",
    dataField: "foo.keyword",
    title: "foo",
    type: "single",
  },
  ...
];

exports.QUERY_LOGIC = {
  and: [
    ...
    "foo",
    ...
  ],
};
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

![Test Image 1](src/images/tosca.png)

