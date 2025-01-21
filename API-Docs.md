## `GET /api/bins` 
`200, list of bins: JSON object array ex. [{"random_id":"abcd123"}, {"random_id":"bcde123"}]`

## `GET /api/new_bin_id` (to get a new `random_id`)
`200, string` (returns a 7-character random string)

## `POST /api/bins Body: {newBinID: string}`
`201, JSON object with new bin data ex. {"random_id":"abcd123"}`

## `GET /api/bins/:random_id`
`200, {random_id: string, requests: Array<{method: string, path: string, headers: Object, body: Object, date: string, time: string}>`

## `DELETE /api/bins/:random_id`
`204`

---

## `GET /api/bins/:random_id/requests/:request_id`
`200, {id: number, bin_id: number, raw_request_id: number, method: string, path: string, timestamp: string, headers}`

## `/api/bins/:id/requests` 
Do we need a separate API endpoint for this? Request items info is being sent w/ the bin (see GET /api/bins/:id above). Request items are created when a POST request is sent to the bin receiving URL.

