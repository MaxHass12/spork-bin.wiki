## Ping's notes on the backend

### Backend structure
- named `server.js` file `app.js` instead
  - moved API routes into a separate `routes/api.js` file

### To-Dos
- rename functions in routes based on imports from `./config/db` file
- implement `binIdInUse` function based on connection to PG DB

### Questions
- are we good with 7 character strings for the `random_id`? Strong opinions on how these should be created? (currently using 7 char strings w/ lowercase letters and digits 0-9)


