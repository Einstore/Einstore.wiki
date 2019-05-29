> For basic variables and template syntax please refer to [Basic email template variables](Basic-email-template-variables)

> For advanced template syntax please refer to [Vapor / Leaf templates documentation page](https://docs.vapor.codes/3.0/leaf/overview/

Apart from basic user and system variables mentioned above, the following is available for this template:

- `#{user.xxx}` - Forgetful user
- `#{verification}` - Authentication code only
- `#{link}` - Link which consists of the link send from the frontend application and an appended `token` parameter

The available data is as follows:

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
   "verification": "eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzY2NjcuNTk2OTA3MSwiZW1haWwiOiJjb3JlQGxpdmV1aS5pbyIsInVzZXJfaWQiOiI5ODk4RURBQy01NTRCLTQxN0QtQjdCNS04RERGNzZDNDlDQjUiLCJ0eXBlIjoicmVjIiwibGluayI6Imh0dHBzOlwvXC9mcm9udGVuZC5leGFtcGxlLmNvbVwvcmVjb3ZlcnkifQ.OIynD77Z7MqAMEXGcvkpf-suz3Mr0hkA3qWvPg3fE4LaioSOkowtd3a4cxSdRj4X5hkla3ugEMHCBPagTJgUMw",
   "link": "https://frontend.example.com/recovery?token=eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzY2NjcuNTk2OTA3MSwiZW1haWwiOiJjb3JlQGxpdmV1aS5pbyIsInVzZXJfaWQiOiI5ODk4RURBQy01NTRCLTQxN0QtQjdCNS04RERGNzZDNDlDQjUiLCJ0eXBlIjoicmVjIiwibGluayI6Imh0dHBzOlwvXC9mcm9udGVuZC5leGFtcGxlLmNvbVwvcmVjb3ZlcnkifQ.OIynD77Z7MqAMEXGcvkpf-suz3Mr0hkA3qWvPg3fE4LaioSOkowtd3a4cxSdRj4X5hkla3ugEMHCBPagTJgUMw"
}
```