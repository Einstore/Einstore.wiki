> For basic variables and template syntax please refer to [Basic email template variables](Basic-email-template-variables)

> For advanced template syntax please refer to [Vapor / Leaf templates documentation page](https://docs.vapor.codes/3.0/leaf/overview/

Apart from basic user and system variables mentioned above, the following is available for this template:

- `#{user.xxx}` - Registered user
- `#{verification}` - Authentication code only
- `#{link}` - Link which consists of the link send from the frontend application and an appended `token` parameter

The available data is as follows:

```json
{
   "user": {
      "id": "456AF0F0-0F9E-40C9-8DC1-755B1D411D33",
      "lastname": "Rafaj",
      "registered": 580859140.80916405,
      "firstname": "Ondrej",
      "username": "rafiki",
      "email": "rafaj@example.com",
      "verified": false,
      "su": false,
      "disabled": false
   },
   "verification": "eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzkxNDAuODUyODUsImVtYWlsIjoicmFmYWoyQGxpdmV1aS5pbyIsInVzZXJfaWQiOiI0NTZBRjBGMC0wRjlFLTQwQzktOERDMS03NTVCMUQ0MTFEMzMiLCJ0eXBlIjoicmVnIiwibGluayI6Imh0dHBzOlwvXC9mcm9udGVuZC5leGFtcGxlLmNvbVwvcmVnaXN0cmF0aW9uIn0.O4smb0by2my1W_WhxOWfwi_hT7cY7i7zd8wscY32Rby5vTJDZx2-L55vpelBQBhvSFgTNeOsMkIRSvhX-b7iwg",
   "link": "https://frontend.example.com/registration?token=eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE1NTkzMzkxNDAuODUyODUsImVtYWlsIjoicmFmYWoyQGxpdmV1aS5pbyIsInVzZXJfaWQiOiI0NTZBRjBGMC0wRjlFLTQwQzktOERDMS03NTVCMUQ0MTFEMzMiLCJ0eXBlIjoicmVnIiwibGluayI6Imh0dHBzOlwvXC9mcm9udGVuZC5leGFtcGxlLmNvbVwvcmVnaXN0cmF0aW9uIn0.O4smb0by2my1W_WhxOWfwi_hT7cY7i7zd8wscY32Rby5vTJDZx2-L55vpelBQBhvSFgTNeOsMkIRSvhX-b7iwg"
}
```