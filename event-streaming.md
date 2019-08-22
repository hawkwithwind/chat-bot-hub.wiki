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