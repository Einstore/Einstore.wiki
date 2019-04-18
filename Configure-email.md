Mailing is configured through two optional environmental variables based on the service you would like to use.

Available are:
* [SMTP](#SMTP)
* [Mailgun API](#MAILGUN_API)

#### SMTP

SMTP is configured via `APICORE_MAIL_SMTP` and through a single connection string in a `smtp_server;username;password;port` format. The port is optional and defaults to `25`

An example connection string would be `smtp.mailgun.org;postmaster@example.com;537ea7afcc3206cc327d76e7b1874efd`

> There is currently an issue with SMTP on other but 25 port with some providers, we know about the issue and are working on it

#### Mailgun API

Should you decide to use Mailgun API you will need to setup a domain `APICORE_MAIL_MAILGUN_DOMAIN` and a secret key `APICORE_MAIL_MAILGUN_KEY`.

If you set Mailgun credentials, these will trump SMTP settings.