```
GET /reports/id
```

Response
--------

### Data fields

Field      | Description
-----------|------------
`id`       | A unique identifier for the bug report.
`title`    | A title that succinctly describes the bug that was reported.
`project`  | The name of the project that the bug report is part of.
`assignee` | The name of the person the bug report is assigned to.
`reported` | The date and time (in UTC) the bug report was submitted.

### Example
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "a697b3c9-14d2-4f4d-ad45-2c5af8f133e4",
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App",
  "assignee": "Simon",
  "reported": "2016-03-14T13:09:24.3749378Z"
}
```