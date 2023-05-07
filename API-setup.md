# Server setup

* cd server
* cat > .env
  * PORT=<PORT_NUMBER>
  * DB_USERNAME=<REMOTE_DB_USERNAME>
  * DB_PASSWORD=<REMOTE_DB_PASSWORD>
  * DB_NAME=<REMOTE_DB_NAME>
  * GEOKEO_API_KEY=<GEOKEO_API_KEY>
  * LOGIN_UUID_KEY=<UUID>
  * LOGIN_PRIVATE_KEY="<RSA_PRIVATE_KEY>"
    * this is not always necessary, for more information read [JWT Authorization](<JWT Authorization>)

### Running the server
* npx nodemon index.ts

then navigate to localhost:<PORT_NUMBER>

### More information about the setup and available commands:
* npm run
* npm help