# Server setup

* cd  server
* cat > .env
  * PORT=<PORT_NUMBER>
  * DB_USERNAME=<REMOTE_DB_USERNAME>
  * DB_PASSWORD=<REMOTE_DB_PASSWORD>
  * DB_NAME=<REMOTE_DB_NAME>

### Building typescript code
* npm run build

### Running the server
* npx nodemon index.ts (rebuilds and runs the server)
* npm run start (runs the server)

then navigate to localhost:8000

### For more information about the setup and available commands:
* npm run
* npm help