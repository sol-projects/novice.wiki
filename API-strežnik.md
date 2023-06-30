# Nastavitev strežnika

* cd server
* cat > .env
  * PORT=<PORT_NUMBER>
  * DB_USERNAME=<REMOTE_DB_USERNAME>
  * DB_PASSWORD=<REMOTE_DB_PASSWORD>
  * DB_NAME=<REMOTE_DB_NAME>
  * GEOKEO_API_KEY=<GEOKEO_API_KEY>
  * LOGIN_UUID=<UUID>
  * LOGIN_PRIVATE_KEY="<RSA_PRIVATE_KEY>"
    * to ni vedno potrebno, za več informacij preberi [JWT Avtorizacija](<JWT Avtorizacija>)

### Zagon strežnika
* npx nodemon index.ts

strežnik se odpre na localhost:<PORT_NUMBER>

### Za več informacij:
* npm run
* npm help