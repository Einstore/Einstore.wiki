> For basic variables and template syntax please refer to [Basic email template variables](Basic-email-template-variables)

> For advanced template syntax please refer to [Vapor / Leaf templates documentation page](https://docs.vapor.codes/3.0/leaf/overview/

Apart from basic user and system variables mentioned above, the following is available for this template:

- `#{sender.xxx}` - User who triggered the invitation (inviter)
- `#{user.xxx}` - Invitee
- `#{verification}` - Authentication code only
- `#{link}` - Link which consists of the link send from the frontend application and an appended `token` parameter

The available data is as follows:

```json
{
   "user": {
      "id": "32C0D915-A51A-4978-A0C8-986AC3C438C5",
      "lastname": "Rafaj",
      "registered": 580858674.02515697,
      "firstname": "Ondrej",
      "username": "",
      "email": "rafaj@example.com",
      "verified": false,
      "su": false,
      "disabled": false
   },
   "verification": "eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzg3NTMuNzQzODc0MSwiZW1haWwiOiJyYWZhakBsaXZldWkuaW8iLCJ1c2VyX2lkIjoiMzJDMEQ5MTUtQTUxQS00OTc4LUEwQzgtOTg2QUMzQzQzOEM1IiwidHlwZSI6ImludiIsImxpbmsiOiJodHRwczpcL1wvZnJvbnRlbmQuZXhhbXBsZS5jb21cL2ludml0ZSJ9.ypzKCl2ILWAo5yU2BjUJg2qHT9rZTaTdjU493mCPchcgjY00jkSl9KvAnr4GjD6IbqG6RuzVS18kyaJsltAUzg",
   "sender": {
      "password": "$2b$04$MZJbKjcclwmDbWF0MCVIvesaYrjBlCtdErqIYnY9FBZPv19ORao8G",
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
   "link": "https://frontend.example.com/invite?token=eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzg3NTMuNzQzODc0MSwiZW1haWwiOiJyYWZhakBsaXZldWkuaW8iLCJ1c2VyX2lkIjoiMzJDMEQ5MTUtQTUxQS00OTc4LUEwQzgtOTg2QUMzQzQzOEM1IiwidHlwZSI6ImludiIsImxpbmsiOiJodHRwczpcL1wvZnJvbnRlbmQuZXhhbXBsZS5jb21cL2ludml0ZSJ9.ypzKCl2ILWAo5yU2BjUJg2qHT9rZTaTdjU493mCPchcgjY00jkSl9KvAnr4GjD6IbqG6RuzVS18kyaJsltAUzg"
}
```