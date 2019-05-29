It is possible to use Github as a single-sign-on service for Einstore.

### Setup a Github OAuth application

In order to setup the authentication you will need a Github OAuth application which handles the authentication and generates a callback payload which will be sent back to your Einstore.

1) On the home page of your organisation, go to the settings
2) Click OAuth applications
[[/images/auth/apps.png|alt=OAuth Applications]]
3) Setup an application
[[/images/auth/github/oauth.png|alt=OAuth Application]]

### Configure Einstore

#### Mandatory
* Enable Github login using `APICORE_AUTH_GITHUB_ENABLED`
* Set app client Id `APICORE_AUTH_GITHUB_CLIENT`
* Setup client secret `APICORE_AUTH_GITHUB_SECRET`

#### Optional variables
* Teams (comma separated) to have access to the Admin panel using `APICORE_AUTH_GITHUB_TEAMS`
* Enterprise Github server URL (http://github.example.com) using `APICORE_AUTH_GITHUB_HOST`
* Enterprise Github auth API URL (http://github.example.com/api) using `APICORE_AUTH_GITHUB_API`


