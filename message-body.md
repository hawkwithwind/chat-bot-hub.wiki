# common header
```
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_..."  // for private msg, groupId == ""
}
```

# text message
```
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_...",
  "content": "...",
  "msgSource": {                      // for private msg, no msgSource block
    "atUseList": ["wxid_...", ...]    // there maybe other fields in msgSource block, you can ignore those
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
