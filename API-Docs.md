## `GET /api/bins` (to get a new `random_id`)
`{list_of_bins: string[]}`

## `GET /api/random_bin_id`
`{random_bin_id: string}`

## `POST /api/bins` (POST request creates new bin)
    - /api/bins/:random_id (GET request gets bin info)
    - /api/bins/:random_id/requests (POST request creates new request for that bin)
    - /api/bins/:random_id/requests/:request_id (GET request sends details for that request)
