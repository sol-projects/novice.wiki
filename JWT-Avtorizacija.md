JWT žetoni se uporabljajo za varnost, da ne more spreminjati neavtoriziran uporabnik novic.

# Metode generacije JWT žetonov:
## Online generacija
Lahko uporabiš spletno stran kot je https://jwt.io/ za generiranje žetona.
payload:
```
{
  "sub": "e2aa56c2-6b3b-4656-ac3e-46eaca494d9a",
  "role": "admin"
}
```
## Lokalna generacija
/news/login generira žeton, ki je aktiven 1 uro. Če uporabljaš to metodo, mora imeti .env datoteka v /server definiran LOGIN_PRIVATE_KEY in LOGIN_UUID in mora to biti zapisano v bazi skupaj z RSA ključem. 

# Avtorizacija
Uporabnik je administrator, če je v podatkovni bazi definiran pod uporabniki:
```
{
  "role":"admin",
  "public_key":"<LOGIN_PUBLIC_KEY>",
  "uuid":"<LOGIN_UUID>"
}
```

# CURL primer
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