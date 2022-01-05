To upload a build you have to send the binary in a POST request to the `/apps` endpoint authorised with an upload token. Admins or developers can generate upload API keys in an admin panel. Tokens should be sent in a `Authorization` header as a Token value.

```bash
curl \
   -X POST \
   -H "Authorization: Token XXXXXX-XXXXXX-XXXXXX-XXXX" \
   -d @myfilename \
   https://api.example.com/builds
```

The upload URL takes the following GET (query string) parameters:

### Tags

Format: `/builds?tags=tag1|tag2|tag3`.

More on tags [here](https://github.com/Einstore/Einstore/wiki/Tags)

### Source control

You can include three values for your commit or PR (or MR for merge request). These are an `id` (or a commit hash), `url` and a `message`. All three are optional and interface will be generated with whatever info you pass through.

The commit and PR (MR) don't have to originate from git, all three values will take any string so you can use any existing source control system you are already comfortable with.

_**Commit**_ example `/builds?sc[commit][id]={id}&sc[commit][url]={url}&sc[commit][message]={message}`

_**PR**_ example `/builds?sc[pr][id]={id}&sc[pr][url]={url}&sc[pr][message]={message}`

### Project management

Project management values work on the same principle as the source control. You can specify three values, `id`, `url` and a `message`. As the link needs to be generated on the CI, you can use any project management or bug tracking system available and connect it to the Einstore.

_**Example**_ `/builds?pm[ticket][id]={id}&pm[ticket][url]={url}&pm[ticket][message]={message}`


### Full example

```
/builds
   ?token={{TEST_UPLOAD_KEY}}
   &tags=boost|bricks|bricklayer_1.2.3|mortar_v12
   &pm[ticket][url]=http://jira.example.com/tickets?id=123456
   &pm[ticket][message]=Build a wall, big wall, we are good at building walls!\nVERY GOOD!
   &sc[commit][id]=ig84rtx1984r9h2837yrx28
   &sc[commit][url]=http://github.example.com/commit/ig84rtx1984r9h2837yrx28
   &sc[commit][message]=Another brick in the wall!
   &sc[pr][url]=http://github.example.com/pull/6
   &sc[pr][message]=Adding bricks\nAnd mortar
```

   