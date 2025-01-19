### What happens when a user visits https://rbaskets.in/web? (hypothetically)

- Issues GET request to the main URL
    - Backend generates a unique `random_id` for a new bin
        - Make sure it checks if that `random_id` is already being used by an existing bin
    - Frontend displays the `random_id` (accessed from backend via API endpoint. Could save it as state and only request a new one via GET request when needed?)
- User hits “Create” button
    - Frontend sends POST request to backend API endpoint with the designated `random_id`
    - Backend creates new bin (checking that the `random_id` sent from the frontend isn't already in use) and adds it to the PostgreSQL database
    - Frontend displays the new bin under “My Bins” and provides functionality to click on it
- User clicks bin name
    - Frontend sends GET request to backend API endpoint
    - Backend sends bin and requests data from both PG and MongoDB
    - Frontend displays the name of the bin (its `random_id`) and the receiving URL that users can use to receive webhook requests
    - Frontend displays (or user can click each request to view) data for *all* requests made to that bin (request method, path, headers, and body) 
- Webhook sends request to bin’s receiving URL
    - Backend receives POST request at the bin's receiving URL. Should we also set up the API endpoint to handle POST requests to create new request items? (might be nice for testing)
    - Backend creates new request item for that bin - needs to correlate `random_id` w/ the bin’s actual `id` in both PostgreSQL and MongoDB
        - Store request data in PostgreSQL
        - Store request body in MongoDB
    - Upon bin page refresh (unless using websockets for real-time functionality), the front-end sends a GET request to backend API endpoint
        - Backend sends request item data from both PG and MongoDB
        - Frontend renders the new request item data (along w/ existing request items data for that bin)
- User clicks delete button for a bin
    - Frontend sends DELETE request to /api/bins/:id
    - Backend deletes the bin in PG, and all of its associated requests in MD
    - Frontend deletes the bin and all of its requests from the UI
- Questions
    - Do we need/want separate API endpoints for PG and MongoDB request data?

[Our requirements - Basecamp doc](https://3.basecamp.com/3695031/buckets/39803221/documents/8221501483)---

- What packages/libraries to use?
    - PostgreSQL: `pool`
    - MongoDB: `mongoose`