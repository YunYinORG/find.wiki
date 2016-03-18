## POST `find.yunyin.org/notify/`
```
{'name':"失主姓名",'number':"失主卡号","school","失主学校ID"}
```

返回
```
{'status'："状态标志",'message':"信息"}
```
状态说明
```
SUCCESSS = 1 #通知成功
NO_USER = 2 #无用户信息，需要下一步广播
UNLOGIN = 0 #需要登录
NO_PHONE = -2 #需要绑定手机
LIMITED = -3 #禁止发布
```

##广播 POST `/notify/broadcast`
无法短信通知时调用此接口
```
{'sch':"学校ID",'msg':"附加消息"}
```
返回
```
```
