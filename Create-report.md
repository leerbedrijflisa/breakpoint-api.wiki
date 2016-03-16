```
POST /reports/
```

Request
--------

### Data fields

Field      | Description                                                  | Required
-----------|--------------------------------------------------------------|
`title`    | A title that succinctly describes the bug that was reported. | Required
`project`  | The name of the project that the bug report is part of.      | Required

### Example
```HTTP
HTTP/1.1 201 Created
Content-Type: application/json

{
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App"
}
```