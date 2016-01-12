**简要描述：** 
- 平台用户注册
- 第三方用户注册


**请求URL：** 
- ` */Appregister `
  
**请求方式：**
- POST 

**请求JSON**
```
  {
      "username": "12154545",
      "password": "*****",
      "nickname": "屌丝",
      "userpic": "image/a.png"
     "source":"0"|"1"|"2"|"3"
    }
  }
```
**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|username |是  |string |用户名（电话号码或第三方账号APPID）|
|password |是  |string | 密码  （第三方账号token）  |
|nickname |否  |string | 昵称     |
|userpic |否  |string | 用户头像    |
|source  |否   |string | 账号来源(APP或第三方账号):0-APP;1-QQ;2-微信;3-新浪微博|

 **返回示例**
```
  {
    "code": 200,
    "data": {
      "username": "12154545",
      \"nickname\": "吴系挂",
	  \"groupid\": \"1",
	  \"token\":\"xxxxxxx\";
	  \"usersig\":\"xxxxxx\"
    }
  }
```
 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|groupid |string   |用户组id，1：有直播权限用户；2：普通用户  |
|error_code |string|响应成功:200;响应失败:404  |
|token |string|API后台认证依据  |
|usersig |string|腾讯tsl认证依据 |


