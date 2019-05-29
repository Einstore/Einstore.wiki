Each email template has some basic properties that can be used to customise the message for your users.

The basic data is information about
* the user in question
* info/config of the server
* any frontend settings available

You can access these variables through the following (dot) syntax:
```html
<body>
   <h1>Hello #(user.firstname) #(user.lastname)</h1>
   <p>Your password reset link is ...</p>
</body>
```

> More on the available tags and template syntax can be found on [Vapor / Leaf templates documentation page](https://docs.vapor.codes/3.0/leaf/overview/)

The JSON representation of all available variables is as follows:

```json
{
   "user": {
      "id": "9898EDAC-554B-417D-B7B5-8DDF76C49CB5",
      "lastname": "Admin",
      "registered": 580842392.63387001,
      "firstname": "Super",
      "username": "admin",
      "email": "core@liveui.io",
      "verified": true,
      "su": true,
      "disabled": false
   },
   "info": {
      "config": {
         "single_team": false,
         "gitlab_enabled": false,
         "allow_login": true,
         "allow_invitations": true,
         "github_enabled": false,
         "allowed_gitlab_groups": [],
         "allow_registrations": true,
         "domain_invitations_restricted": false,
         "allowed_github_teams": [],
         "allowed_registration_domains": []
      },
      "name": "API Core!",
      "url": "http://localhost:8080",
      "icons": [{
         "url": "http://localhost:8080/server/image/16",
         "size": 16
      }, {
         "url": "http://localhost:8080/server/image/64",
         "size": 64
      }, {
         "url": "http://localhost:8080/server/image/128",
         "size": 128
      }, {
         "url": "http://localhost:8080/server/image/192",
         "size": 192
      }, {
         "url": "http://localhost:8080/server/image/256",
         "size": 256
      }, {
         "url": "http://localhost:8080/server/image/512",
         "size": 512
      }]
   },
   "settings": {
      "style_primary_action_color": "color",
      "style_primary_action_background_color": "color"
   }
}
```