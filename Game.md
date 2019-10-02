
# WebSocket

## 服务器地址

[ws://103.127.126.227:3001]()


## 规范

数据格式：```WebSocket```的收发均使用```JSON```字符串

## 心跳机制
服务端大概50秒会先客户端发送一次心跳数据

**心跳数据：** `{"event":"ping"}`

## 请求方法


### 账户登录
登录时请求连接，握手成功后主动发送登录请求，如下

1. 有效账户
```php
// 请求数据
{"event": "login", "username": "lai", "password": "lai"}

// 返回数据
{"event": "login", "code": 0, "expired": "2019-10-07"}
```

2. 过期账户（账户存在，但是已过期）
```php
// 请求数据
{"event": "login", "username": "test", "password": "test123"}

// 返回数据
{"event": "login", "code": 2, "password": "账户已到期"}
```

3. 无效账户（账户不存在或密码错误）
```php
// 请求数据
{"event": "login", "username": "test", "password": "随便编写错误密码"}

// 返回数据
{"event": "login", "code": 1, "password": "账户验证失败"}
```


### 游戏网址链接
- 监听对象有接收到网址消息时推送给服务端；服务端获取到结果后再推送给客户端
- 返回数据的先后顺序并不确定，有可能最后发送的网址最先拿到结果。

* #### 范例

```php
// 正确网址
{"event": "message", "wxid": "1234566@chatroom", "url": "http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT0yODEyNDZfdW5pZD0xNDQ2MTM1"}

// 正确网址
{"event": "message", "wxid": "1234566@chatroom", "url": "http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT0zOTM1NjVfdW5pZD0xNjA1MDU5"}

// 正确网址
{"event": "message", "wxid": "1234566@chatroom", "url": "http://game.com/?state=c2NlbmU9cmVjb3JkX2lkPTIyMTQ5MDM"}

// 无效的网址，服务端直接过滤，客户端不收到任何返回数据
{"event": "message", "wxid": "1234566@chatroom", "url": "http://baidu.com/"}
{"event": "message", "wxid": "1234566@chatroom", "url": "http://game.com/?state=c2NlbmDDDDyMTQ5MDM"}

// XML格式
{"event": "message", "wxid": "1234566@chatroom", "message": "<?xml version='1.0'?><msg><appmsg><title>20人游戏(房间号:945996)</title><des>http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT05NDU5OTZfdW5pZD0xMzMwMDY4</des><action>view</action><type>5</type><showtype>0</showtype><soundtype>0</soundtype><mediatagname /><messageext /><messageaction /><content /><contentattr>0</contentattr><url>http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT05NDU5OTZfdW5pZD0xMzMwMDY4</url><lowurl /><dataurl /><lowdataurl /><songalbumurl /><songlyric /><appattach><totallen>0</totallen><attachid /><emoticonmd5 /><fileext /><cdnthumbaeskey /><aeskey /></appattach><extinfo /><sourceusername /><sourcedisplayname /><thumburl /><md5 /><statextstr /><webviewshared><jsAppId /></webviewshared></appmsg><fromusername>wxid_7349883499022</fromusername><scene>0</scene><appinfo><version>1</version><appname></appname></appinfo><commenturl></commenturl></msg>"}
```

* #### 参数列表 (参数均为字符串格式)

- event: 固定格式
- wxid: 是群的微信号
- message: 微信信息XML
- url: 游戏网址链接
- **注意：url和message只传1个，目前只需传message就够了。如果两个都传，url不生效。**

* #### 返回数据
```php
{
	"event":"message",
	"errorCode":0,
	// 群号wxid
	"wxid":"1234566@chatroom",
	// 原始链接
	"url":"http:\/\/game.com\/?state=c2NlbmU9YW5iYW9fcm9vbT0yODEyNDZfdW5pZD0xNDQ2MTM1",

	// 房间信息
	"room":{
		"id":281246, // 房间号
		"banker":593179, // 庄家ID
		"players":[
			// 第一个玩家
			{
				"id":414327, // 玩家ID
				"nickname":"\u519b\u56e2\u957f", // 玩家昵称
				"headimgurl":"http:\/\/thirdwx.qlogo.cn\/mmopen\/vi_32\/AE8BiaUyR4eCBZ7w8OU26YZCVdxfSKEzcxXao8rx4ib3t5DpzbTTb4fnRyjMjABicmFPSX3CPwL6k5gpaQpZkHOBA\/132", // 玩家头像
				"value":-6000
			},
			// 第二个玩家
			{
				"id":748244,
				"nickname":"\uff0c",
				"headimgurl":"http:\/\/thirdwx.qlogo.cn\/mmopen\/vi_32\/ELErmFOqFywxXITNRic6Ekfgt2fZ0LqjwhCNRmoUblCAeicI9XkEQicTK7lb0Hkib0YGia3nRp1IfuEnOvFdmmGs9QA\/132",
				"value":-5000
			},
			{
				// 更多的玩家分数……
			}
		]
	}
}
```

* #### 微信信息XML
```php
<?xml version="1.0"?>
<msg>
	<appmsg appid="" sdkver="0">
		<title>20人游戏(房间号:945996)</title>
		<des>http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT05NDU5OTZfdW5pZD0xMzMwMDY4</des>
		<action>view</action>
		<type>5</type>
		<showtype>0</showtype>
		<soundtype>0</soundtype>
		<mediatagname />
		<messageext />
		<messageaction />
		<content />
		<contentattr>0</contentattr>
		<url>http://game.com/?state=c2NlbmU9YW5iYW9fcm9vbT05NDU5OTZfdW5pZD0xMzMwMDY4</url>
		<lowurl />
		<dataurl />
		<lowdataurl />
		<songalbumurl />
		<songlyric />
		<appattach>
			<totallen>0</totallen>
			<attachid />
			<emoticonmd5 />
			<fileext />
			<cdnthumbaeskey />
			<aeskey />
		</appattach>
		<extinfo />
		<sourceusername />
		<sourcedisplayname />
		<thumburl />
		<md5 />
		<statextstr />
		<webviewshared>
			<jsAppId />
		</webviewshared>
	</appmsg>
	<fromusername>wxid_7349883499022</fromusername>
	<scene>0</scene>
	<appinfo>
		<version>1</version>
		<appname></appname>
	</appinfo>
	<commenturl></commenturl>
</msg>
```

