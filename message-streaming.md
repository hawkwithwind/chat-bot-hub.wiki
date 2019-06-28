# 概览
1. chathub 提供一个websocket服务，可以下发消息 <br/> (第一期仅聊天消息、第二期考虑加入朋友圈消息）
2. 客户端连接到服务器，通过jwt鉴权
3. 连接成功后，客户端通过此连接提交sub请求
4. 服务器根据客户端sub请求，下发实时消息

# 授权过程
1. chathub的用户是account。account具备完整全部的权限。
2. 为了进行权限控制，account可以进行自定义授权，作为权限扩展。
3. account向chathub请求一个新的子账号jwt。在这个jwt中可以包含一组metadata，供account今后鉴权使用。此外还会包含account的自定义鉴权地址。
4. 服务器收取到jwt后，若发现改账号为子账号类型，会请求account的鉴权地址，携带jwt metadata，以及此次请求资源的动作和内容。
5. account鉴权地址返回200，则授权通过；其他状态码，则授权失败。

# account 子账号授权接口
```js
地址 chathub/sdktoken/child
方法 POST application/json
HEADER X-AUTHORIZE: ...
       X-CLIENT-TYPE: sdk
参数 
{
  "expireAt": "2029-01-01T00:00:00Z", //default 7 days later
  "metadata": "{json string define by account expansion}",
  "authUrl": "http://host:port/path...", // auth url, currently didn't consider security, 
                                         // keep all nodes in same  intranet is ok.
}

返回
{
  "token":        tokenString,
  "refreshToken": refreshToken,
  "expireAt":     "2029-01-01T00:00:00Z"
}
```

# account 鉴权接口
```js
地址 host:port/account/customize/auth/path
方法 POST  application/json
传入参数
{
  "metadata": {...},
  "resources": [      
          { 
              "botId": "bot001",
              "resourceType": "message", //message, moment
              "actionType": "subscribe", // subscribe, unsubscribe 对于授权，只需要验证sub
              "chatusers": ["..."], //chatuser wxids
              "chatgroups": ["..."], //chatgroup wxids "...@chatroom"
           }, {
              "botId": "bot002",
              "chatusers": ["..."], //chatuser wxids
              "chatgroups": ["..."], //chatgroup wxids "...@chatroom"
           }
  ]
}
返回code
403  禁止方法
200  允许访问
其他  禁止访问

返回值
{
  "code": 123,
  "message": "失败理由"
}

当禁止访问时，HTTP 响应体中的code和message将会返回给客户端，方便理解和排查问题。
```
# sub/unsub
需要在长连接中进行sub/unsub，这样服务器可以识别客户端。（这样可以允许一个key多端登录）

可以在一个请求中同时进行批量sub/unsub。

```js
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

# 服务架构
```
                         multi grpc tunnels            multi chathub servers
     +---------------+                                +-----------------------------+
     |               | <----streaming grpc tunnel---> |  map[streamId]{             |
     |    multi      |                                |    streaming tunnel {       |
     |  streaming    |                                |       bots: []              |
     |   servers     |                                |  }                          |
     |               |                                |                             |
     +---------------+                                +-----------------------------+
             |
             v
     +-------------------+ 
     | Socket.io server  |
     +-------------------+ 
```

