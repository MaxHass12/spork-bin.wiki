## `GET /api/bins` (to get a new `random_id`)
`200, {list_of_bins: string[]}`

## `GET /api/new_bin_id`
`200, {new_bin_id: string}`

## `POST /api/bins || {new_bin_id: string}`
`201, {}`

## `GET /api/bins/:id`
```javascript 200, {request_url: string, requests: Array<{method: string, path: string, headers: Object, body: Object, date: string, time: string}>```

## `DELETE /api/bins/:id`
`204`

---

## `POST /api/bins` (POST request creates new bin)
    - /api/bins/:random_id (GET request gets bin info)
    - /api/bins/:random_id/requests (POST request creates new request for that bin)
    - /api/bins/:random_id/requests/:request_id (GET request sends details for that request)
