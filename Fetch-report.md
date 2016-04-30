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
`status`   | The status of the project.
`reported` | The date and time (in UTC) the bug report was submitted.
`comments` | A comment that users may use to give more information.

### Example
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "a697b3c9-14d2-4f4d-ad45-2c5af8f133e4",
  "title": "The app crashes when you don't do anything.",
  "project": "Idle App",
  "assignee": "User",
  "status": "open",
  "reported": "2016-03-14T13:09:24.3749378Z",
  "comments": [
    {
      "id": "3a6e8564-beb2-41d2-af73-8cf6079fbb53",
      "username": "Name of user",
      "comment": "Text for comment",
      "datetime": "2016-04-26T07:19:32.2997737Z"
    },
    {
      "id": "b16f3d2c-3f3d-44f1-819a-4746b1b4cd51",
      "username": "Name of user",
      "comment": "Text for comment",
      "datetime": "2016-04-26T07:20:52.6737761Z"
    }
  ]
}
```