All email templates can be configured through a template package, the basic one is located on https://github.com/Einstore/BaseEmailTemplates and should serve as an example package you can create for your instance of Einstore.

* [Basic variables available in all templates](Basic-email-template-variables)
* [New build uploaded notification template](New-build-email-template)
* [Confirm registration template](Confirm-registration-template)
* [Confirm invitation template](Confirm-invitation-template)
* [Forgotten password template](Forgotten-password-template)

The package consists of a package file in a json format which consists of an array with template names and a link to the resource. The resource can be hosted wherever as long as Einstore can reach it during its launch process.

```json
{
  "name": "Einstore email templates",
  "items": [
    {
      "name": "email.invitation.html",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.invitation.html.leaf"
    },
    {
      "name": "email.invitation.plain",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.invitation.plain.leaf"
    },
    {
      "name": "email.password-recovery.html",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.password-recovery.html.leaf"
    },
    {
      "name": "email.password-recovery.plain",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.password-recovery.plain.leaf"
    },
    {
      "name": "email.registration.html",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.registration.html.leaf"
    },
    {
      "name": "email.registration.plain",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.registration.plain.leaf"
    },
    {
      "name": "email.app-notification.html",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.app-notification.html.leaf"
    },
    {
      "name": "email.app-notification.plain",
      "link": "https://raw.githubusercontent.com/Einstore/BaseEmailTemplates/master/Templates/email.app-notification.plain.leaf"
    }
  ]
}
```
<small><i>Example package file</i></small>

> Relative links won't work, all templates need to be referenced in an absolute URL

To point Einstore to a custom package you need to change `APICORE_MAIL_TEMPLATES` environmental variable, this needs to be in a string format of a full link.