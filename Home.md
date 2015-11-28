# API Document

## List all photos

- method: GET
- endpoint: /list
- example output

```
[
  {
    "id": 1,
    "pid": "956586",
    "photo_url": "https://digicolle-clipper.s3.amazonaws.com/956586_1448688194631.png",
    "timestamp": "2015-11-28T05:23:18.802Z"
  }, {
    "id": 2,
    "pid": "908822",
    "photo_url": "https://digicolle-clipper.s3.amazonaws.com/908822_1448688318963.png",
    "timestamp": "2015-11-28T05:25:30.362Z"
  }, {
    "id": 3,
    "pid": "908822",
    "photo_url": "https://digicolle-clipper.s3.amazonaws.com/908822_1448688377359.png",
    "timestamp": "2015-11-28T05:26:19.633Z"
  }
]
```

## upload photo url

- method: POST
- endpoint: /upload
- parameters:
  - ndl_id
  - photo
- returns insert result