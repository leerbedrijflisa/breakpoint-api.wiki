```
GET /reports/
```

Request
-------

### Query parameters

Field   | Description
--------|------------
sort    | The name of the data field you want to sort by.
order   | The order you want the items to display in, either asc or desc.
project | The name of the project you want to filter by.
status  | The current status of the projects to filter by, either open, fixed, closed, won't fix, won't fix (approved)


Response
--------

### Data fields

Field      | Description
-----------|------------
`id`       | A unique identifier for the bug report.
`title`    | A title that succinctly describes the bug that was reported.
`project`  | The name of the project that the bug report is part of.
`reported` | The date and time (in UTC) the bug report was submitted.
`status`   | The status of the report that the bug report is currently in.

### Example
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

[{
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App"
}, {
  "title": "The app doesn't do anything when it crashes.",
  "project": "Crash App"
}]
```