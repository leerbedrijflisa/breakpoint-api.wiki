```
POST /reports/
```

Request
--------

### Data fields

Field      | Description
-----------|------------
`title`    | A title that succinctly describes the bug that was reported.
`project`  | The name of the project that the bug report is part of.

### Example
```HTTP
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "cbbc8fbb-c17e-452e-8224-80a6996f9f16",
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App"
  "reported": "2016-03-15T13:13:19.5847304Z"
}
```