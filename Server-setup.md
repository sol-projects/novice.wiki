# Server setup

* cd  server
* cat > .env
  * PORT=<PORT_NUMBER>
  * DB_USERNAME=<REMOTE_DB_USERNAME>
  * DB_PASSWORD=<REMOTE_DB_PASSWORD>
  * DB_NAME=<REMOTE_DB_NAME>

### Building the server
* npm run build

### Running the server (choose 1)
* npx nodemon index.ts
* npm run start

then navigate to localhost:8000

### For more information about the setup and available commands:
* npm run
* npm help