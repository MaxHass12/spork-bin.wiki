## Ping's notes on the backend

### Backend structure
- named `server.js` file `app.js` instead
  - moved API routes into a separate `routes/api.js` file

### To-Dos
- rename functions in routes based on imports from `./config/db` file
- ~~implement `binIdInUse` function based on connection to PG DB~~
- refine route for GET `/api/bins/:id` based on how the DB connections and JOIN queries are set up
- check if we're adequately avoiding SQL injection

### Questions
- are we good with 7 character strings for the `random_id`? Strong opinions on how these should be created? (currently using 7 char strings w/ lowercase letters and digits 0-9)
- How to join requests data for each bin to that bin, and return all of it together to the front-end? Requires JOINing the bin row from the `bins` table with its `requests` from the requests table, and each `request` with its body data from MongoDB
- Variable naming: `uuid` for `random_id` column in the `Bins` PG table? `uuid` is a specific term, we're not really using that here
- do we want to include 'GMT' w/ time for requests?


