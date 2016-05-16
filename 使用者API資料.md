# API結構  使用者頁面資料

## Base_url: 10.32.21.86:3000/

| Route One             | HTTP verbs       | Description           |  link |
| -------------         |-------------     | ---------             | ------- |
| /api/user/            | GET              | 傳回回所有旅遊者的資訊    |   [→](#1) |
| /api/user/:uid        | GET              | 傳回某個旅遊者的資訊    |   [→](#1) |
| /api/user/            | POST             | 新增一位使用者         |         |
| /api/user/:uid        | PATCH            | 更新旅遊者資訊         |   [→](#2)    |
| /api/user/:uid        | DELETE           | 刪除這個旅遊者(無法使用)         |   [→](#3)   |



#GET /api/user/   <a name="1"/>
傳回所有旅遊者的資訊
##Parameter
```
{

}
```
##Responsive   
status: 200
```
{
     username:String,
     uid:String,
     pwd:String,
     email:String,
     birth:Date,
     gender:String,
     level:String,
     country:String,
     headPic:String

},{}...
```

#GET /api/user/:uid  <a name="1"/>
傳回某個旅遊者的資訊
##Parameter
```
{

}
```
##Responsive   
status: 200
```
{
     username:String,
     uid:String,
     pwd:String,
     email:String,
     birth:Date,
     gender:String,
     level:String,
     country:String,
     headPic:String

}
```
status: 400
```
{
    text:(String)
}
```
status: 401
```
{
    text:(String)
}
```

#POST/api/user/  <a name="1"/>
新增一位旅遊者的資訊
##Parameter
```
{
    username:String,
    uid:String,
    pwd:String,
    email:String,
    birth:Date,
    gender:String,
    country:String,
}
```
##Responsive   
status: 200
```
{
     id:String,  //編號
     uid:String,  //帳號
     username:String,
     pwd:String,
     email:String,
     birth:Date,
     gender:String,
     level:String,
     country:String,
     headPic:String

}
```
status: 400
```
{
    text:(String)
}
```
status: 401
```
{
    text:(String)
}
```
#PATCH /api/user/:uid    <a name="2"/>
更新旅遊者資訊
##Parameter
```
{
    username:(String),
    pwd:(String),
    e-mail:(String),
    birth: (Date),
    gender: (String),
    level: (String),
    country: (String),
    headPic: (String)
}
```
##Responsive
status: 200
```
{
    username:(String),
    uid:(Number),
    pwd:(String),
    email:(String),
    birth: (Date),
    gender: (String),
    level: (String),
    country: (String),
    headPic:String
}
```
status: 400
```
{
    text:(String)
}
```
status: 401
```
{
    text:(String)
}
```
#DELETE /api/user/:uid    <a name="3"/>
刪除這個旅遊者
##Parameter
```
{

}
```
##Responsive
status: 200
```
{
    text : (String)
}
```
status: 400
```
{
    text:(String)
}
```
status: 401
```
{
    text:(String)
}
```