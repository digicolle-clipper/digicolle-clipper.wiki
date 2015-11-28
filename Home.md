# API Document

## List all photos

- method: GET
- endpoint: /list
- example output

```
[{"id":1,"pid":"1117806","photo_url":null,"timestamp":"2015-11-28T02:47:11.225Z"}]
```

## upload photo url

- method: POST
- endpoint: /upload
- parameters:
  - ndl_id
  - photo
- returns insert result