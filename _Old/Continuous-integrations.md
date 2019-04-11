To upload a build you have to send the binary in a POST request to the `/apps` endpoint authorised with an upload token. Admins or developers can generate upload API keys in an admin panel. Tokens should be sent in a `Authorization` header as a Token value.

```ruby
curl \
   -X POST \
   -H "Authorization: Token XXXXXX-XXXXXX-XXXXXX-XXXX" \
   -d @myfilename \
   https://api.example.com/apps
```

The upload URL takes the following GET (query string) parameters:

#### Tags

Format: `?tags=tag1|tag2|tag3`; more on tags [here](https://github.com/Einstore/Einstore/wiki/Tags)

#### Source control

_**Commit**_


#### Project management

   