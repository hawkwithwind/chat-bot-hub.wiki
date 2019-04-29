# common header
```
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_..."
}
```

# text message
```
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_...",
  "content": "...",
  "msgSource": {
    "atUseListr": ["wxid_...", ...]
  }
}
```

# image message
```
{
   COMMON_HEADER,
   imageId: "..."
}

** consider: image base64 code direct send? or pull through http?
             could put them to OSS
```

# app message
```
to be done
```

# app message with mini-program
```
to be done
```
