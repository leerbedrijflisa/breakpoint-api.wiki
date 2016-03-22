```
POST /reports/
```

Request
-------

### Data fields

Field      | Description | Required
-----------|-------------|----------
`title`    | A title that succinctly describes the bug that was reported. | Required
`project`  | The name of the project that the bug report is part of. | Required

### Example
```HTTP
Content-Type: application/json

{
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App"
}
```

Response
-------

### Data fields

Field      | Description
-----------|------------
`id`       | A unique identifier for the bug report.
`title`    | A title that succinctly describes the bug that was reported.
`project`  | The name of the project that the bug report is part of.
`status`   | The status of the report that the bug report is currently in.
`reported` | The date and time (in UTC) the bug report was submitted.

### Example
```HTTP
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "a71a2683-4fd3-499a-b9de-09771f53af5f",
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App",
  "status": "Open",
  "reported": "2016-03-22T09:25:36.7036303Z"
}
```