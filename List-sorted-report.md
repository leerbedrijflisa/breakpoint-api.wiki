```
GET /reports/?sort=project&order=asc
```

Response
--------

### Data fields

Field      | Description
-----------|------------
`id`       | A unique identifier for the bug report.
`title`    | A title that succinctly describes the bug that was reported.
`project`  | The name of the project that the bug report is part of.
`reported` | The date and time (in UTC) the bug report was submitted.

### Example
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

[{
  "id": "9b7b08dd-695b-401f-95d2-3aaacb9ba13f",
  "title": "The app crashes when you don't do anything.",
  "project": "App A",
  "reported": "2016-03-14T13:09:24.3749378Z"
},{
  "id": "06210561-c9ae-4689-93ba-c034f2aa43b3",
  "title": "The app won't stop crashing",
  "project": "App B",
  "reported": "2016-03-14T14:09:24.3749378Z"
}, {
  "id": "ec5a91f4-abfc-45cb-add0-3822bc0d7cb5",
  "title": "The app doesn't do anything when it crashes.",
  "project": "App C",
  "reported": "2016-03-14T15:09:24.3749378Z"
}]
```