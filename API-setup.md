# Server setup

* cd server
* cat > .env
  * PORT=<PORT_NUMBER>
  * DB_USERNAME=<REMOTE_DB_USERNAME>
  * DB_PASSWORD=<REMOTE_DB_PASSWORD>
  * DB_NAME=<REMOTE_DB_NAME>
  * LOGIN_PRIVATE_KEY="<RSA_PRIVATE_KEY>"
    * note that the private key is only necessary for post/put/delete requests

### Running the server
* npx nodemon index.ts

then navigate to localhost:<PORT_NUMBER>

### More information about the setup and available commands:
* npm run
* npm help