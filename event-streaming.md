# Proto

```
rpc EventStreamingTunnel (stream EventRequest) returns (stream EventReply) {}

message EventRequest {
  string eventType = 1;
  string body = 2;
  string botClientId = 3;
  string botClientType = 4;
  string botId = 5;
  string clientId = 6;
  string clientType = 7;
}

message EventReply {
  string eventType = 1;
  string body = 2;
  string botClientId = 3;
  string botClientType = 4;
  string botId = 5;
  string clientId = 6;
  string clientType = 7;
}

```

# 交互流程
0. maneki -> chathub
```
EventRequest {
  eventType "REGISTER"
  body "";
  botClientId "";
  botClientType "";
  botId "";
  clientId "maneki_001";
  clientType "maneki_client";
}
```

1. maneki -> chathub
```
EventRequest {
  eventType "SUBSCRIBE"
  body "";
  botClientId "";
  botClientType "";
  botId "botId001";
  clientId "maneki_001";
  clientType "maneki_client";
}
```

2. chathub -> maneki
```
EventReply {
  eventType "INITSTAGE";
  body "{ url: theurl/thepath, request: base64 }";
  botClientId "c001-xxx";
  botClientType "WECHATBOT";
  botId "botId001";
  clientId "maneki_001";
  clientType = "maneki_client";
}
```

3. maneki -> chathub
```
EventRequest {
  eventType "INITSTAGE";
  body "{ url: theurl/thepath, response: base64 }";
  botClientId "c001-xxx";
  botClientType "WECHATBOT";
  botId "botId001";
  clientId "maneki_001";
  clientType = "maneki_client";
}
```