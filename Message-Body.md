# Common header
```js
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_..."  
}

** for private msg, groupId == ""
```

# Text message
```js
{
  "fromUser": "wxid_...",
  "toUser": "wxid_...",
  "groupId": "wxid_...",
  "content": "...",
  "msgSource": {                      
    "atUseList": ["wxid_...", ...]   
  }
}

** for private msg, no msgSource block
   there maybe other fields in msgSource block, you can ignore those
```

# Image message
```js,
{
   COMMON_HEADER,
   "imageId": "..."
}

** consider: image base64 code direct send? or pull through http?
             could put them to OSS
```

# App message / mini-programs
```js
{
   COMMON_HEADER,
   "content": {
     "msg":{
        "appinfo":{
            "appname":"",
            "version":"1"
        },
        "appmsg":{
            "sourceusername":"gh_43589c05c4a5@app",
            "username":"",
            "androidsource":"0",
            "emoticonshared":{
                "packageflag":"0",
                "packageid":""
            },
            "emotionpageshared":{
                "secondUrl":"null",
                "tid":"0",
                "title":"null",
                "desc":"null",
                "iconUrl":"null",
                "pageType":"0"
            },
            "lowurl":"",
            "md5":"f6aef1091c8b08d6bfac57714d47e4f4",
            "contentattr":"0",
            "designershared":{
                "designername":"null",
                "designerrediretcturl":"null",
                "designeruin":"0"
            },
            "extinfo":"",
            "mediatagname":"",
            "messageaction":"",
            "emoticongift":{
                "packageflag":"0",
                "packageid":""
            },
            "showtype":"0",
            "thumburl":"",
            "type":"33",
            "webviewshared":{
                "jsAppId":"",
                "publisherId":"wxapp_wx26c692ae4824b3bcpages/share/index.html?url=bolome%3A%2F%2Fhome%3Flanding_type%3Dorder_red_pack%26red_pack_id%3D556d23838ccef65bebcc292b32d9f89c&utm_medium=userid_152576326940318",
                "shareUrlOpen":"",
                "shareUrlOriginal":""
            },
            "lowdataurl":"",
            "streamvideo":{
                "streamvideourl":"",
                "streamvideoweburl":"",
                "streamvideowording":"",
                "streamvideoaduxinfo":"",
                "streamvideopublishid":"",
                "streamvideothumburl":"",
                "streamvideotitle":"",
                "streamvideototaltime":"0"
            },
            "weappinfo":{
                "appid":"wx26c692ae4824b3bc",
                "appservicetype":"0",
                "pagepath":"pages/share/index.html?url=bolome%3A%2F%2Fhome%3Flanding_type%3Dorder_red_pack%26red_pack_id%3D556d23838ccef65bebcc292b32d9f89c&utm_medium=userid_152576326940318",
                "version":"47",
                "shareId":"1_wx26c692ae4824b3bc_114727035_1556192738_0",
                "type":"2",
                "username":"gh_43589c05c4a5@app",
                "videopageinfo":{
                    "thumbheight":"336",
                    "thumbwidth":"420",
                    "fromopensdk":"0"
                },
                "weappiconurl":"http://wx.qlogo.cn/mmhead/Q3auHgzwzM66OeyMdcVLbMsvstl97IPKjDw1lHoVgaa6MMtK3kNJQw/96"
            },
            "statextstr":"",
            "template_id":"",
            "title":"我在「Kevin凯文老师严选」赢得红包，送你啦快来领！",
            "websearch":{
                "channelId":"0",
                "rec_category":"0"
            },
            "$":{
                "appid":"",
                "sdkver":"0"
            },
            "appattach":{
                "aeskey":"ad794791c647c1e3de4e6e743b2292a0",
                "cdnthumbheight":"336",
                "cdnthumburl":"305d020100045630540201000204496590ad02033d14b902042ae6607102045cc08430042f6175706170706d73675f363963623666316133383632613433615f313535363132303632323537305f3230343239370204010800030201000400",
                "islargefilemsg":"0",
                "encryver":"1",
                "fileext":"",
                "attachid":"",
                "cdnthumbaeskey":"ad794791c647c1e3de4e6e743b2292a0",
                "cdnthumblength":"4707",
                "cdnthumbmd5":"f6aef1091c8b08d6bfac57714d47e4f4",
                "cdnthumbwidth":"420"
            },
            "content":"",
            "url":"https://mp.weixin.qq.com/mp/waerrpage?appid=wx26c692ae4824b3bc&type=upgrade&upgradetype=3#wechat_redirect",
            "des":"",
            "messageext":"",
            "sourcedisplayname":"Kevin凯文老师严选",
            "action":"view",
            "canvasPageItem":{
                "canvasPageXml":""
            },
            "commenturl":"",
            "dataurl":""
        },
        "commenturl":"",
        "fromusername":"LXD124",
        "scene":"0"
    }
}
```
# Emoji
```js
{
  COMMON_HEADER,
  "content" : {
    "msg":{
        "emoji":{
            "$":{
                "productid":"",
                "cdnurl":"http://emoji.qpic.cn/wx_emoji/PCToaCh1fLx4mobsWu7KZYQKYZL7FBtZfQdd4iaejeRGGsO49r4nvMA/",
                "height":"120",
                "lensid":"",
                "androidmd5":"5612df6c4522aaccf07fc028e8d40621",
                "attachedtextcolor":"",
                "thumburl":"",
                "tousername":"10076249450@chatroom",
                "externmd5":"8999a041ecbc3fb246005c4203c7ff04",
                "s60v3len":"15153",
                "s60v5md5":"5612df6c4522aaccf07fc028e8d40621",
                "tpurl":"",
                "type":"1",
                "aeskey":"89411d5a6ef499c82e9dce22280b52af",
                "tpauthkey":"",
                "width":"108",
                "encrypturl":"http://emoji.qpic.cn/wx_emoji/PCToaCh1fLx4mobsWu7KZYQKYZL7FBtZHCpkib6A7ZOeYFJLATuAVDg/",
                "s60v3md5":"5612df6c4522aaccf07fc028e8d40621",
                "designerid":"",
                "externurl":"http://emoji.qpic.cn/wx_emoji/KicBJeH1w8p1uF2nlFYDdiaDOnoSbQfayuKvS0grXvthmkyEWmGk59hY5B55bsqIt8/",
                "idbuffer":"media:0_0",
                "androidlen":"15153",
                "attachedtext":"",
                "md5":"5612df6c4522aaccf07fc028e8d40621",
                "s60v5len":"15153",
                "fromusername":"ai916563759",
                "len":"15153"
            }
        },
        "gameext":{
            "$":{
                "content":"0",
                "type":"0"
            }
        }
    }
}
```

# MTypes
```js
const messageTypeMapping = {
  // 1 文字消息
  text: 1,
  // 2 联系人推送
  contactPush: 2,
  // 3 图片消息
  image: 3,
  // 37 好友请求消息
  friendRequest: 37,
  // 49 APP消息(文件 或者 链接 H5)
  link: 49,
  // 47 表情
  emoji: 47,
  // 2001 红包消息
  redPacket: 2001,
  // 2000 转账消息
  transfer: 2000,
  // 10000 群变更消息通知
  groupPush: 10000,
  // 10002 状态通知(群中为群变更消息、私信为撤回)
  statusMessage: 10002,
}
```

可参考 https://github.com/hawkwithwind/padchat-client/blob/master/libs/wxSocketMsgRouter.js

# AppMsg type 
```
msg.appmsg.type 
5: H5链接卡片
33 或者 36: 小程序卡片  
```

可参考 https://github.com/hawkwithwind/padchat-client/blob/master/libs/wxSocketMsgRouter.js#L94