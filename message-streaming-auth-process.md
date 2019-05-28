1. on connection

```
请求任何需要validate的接口，返回200即可，推荐 /consts
需要头部包含
X-AUTHORIZE:   jwt
X-CLIENT-TYPE: sdk

例：
curl -H 'X-AUTHORIZE: jwt...' -H 'X-CLIENT-TYPE: sdk' http://web:9000/consts
```

2. sub/unsub

```
connection创建后，进行sub动作来订阅bot信息。通过StreamingCtrl调用完成。
这个grpc调用需要包含metadata ("token", "jwt...")
chathub会根据此metadata决定是否授予相应数据订阅

参考 proto/chatbothub/chatbothub.proto
  
// streaming rpc
rpc StreamingCtrl (StreamingCtrlRequest) returns (OperationReply) {}

StreamingCtrlRequest
{
   "actionType": "MESSAGESTREAMING",
   "actionBody": {
       "bots": [
         {
            "botId": "bot001",
            "sub": {
                "chatusers": [...],
                "chatgroups": [...]
            }, 
            "unsub": {
                "chatusers": [...],
                "chatgroups": [...]
            }
         }, {
            "botId": "bot002"
         } ...
       ]
   }
}
```