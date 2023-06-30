# Methods for generating JWT tokens:
## Online Generator
You can use a website like https://jwt.io/ to generate a token.
The payload should be:
```
{
  "sub": "e2aa56c2-6b3b-4656-ac3e-46eaca494d9a",
  "role": "admin"
}
```
## Local generation
the /news/login endpoint generates a token which is valid for 1 hour. If you are using this method, the .env file must have the fields LOGIN_PRIVATE_KEY and LOGIN_UUID defined. 

# Authorization
A user is authorized with the admin role if the database contains a document with this information:
```
{
  "role":"admin",
  "public_key":"<LOGIN_PUBLIC_KEY>",
  "uuid":"<LOGIN_UUID>"
}
```

# CURL example
```
curl -X POST \
  http://localhost:<PORT>/news/store \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "n": <NUMBER_NEWS_TO_SAVE>,
    "uuid": "<LOGIN_UUID>"
  }'
```