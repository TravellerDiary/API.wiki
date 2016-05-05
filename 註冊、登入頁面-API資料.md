# API結構  註冊、登入 API資料

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description                 |  link |
| -------------        |-------------     | ---------                   | ------- |
| /api/login/          | GET              | 傳回某人登入後的旅遊者id      |   [→](#1) |
| /api/register/:id    | POST             | 新增一個旅遊者               |   [→](#2)    |

//以下為修正過後的

| Route One            | HTTP verbs       | Description                 |  link |
| -------------        |-------------     | ---------                   | ------- |
| /api/user            | GET              | 取得使用者列表的相關資訊      |     |
| /api/user/           | POST             | 新增一個旅遊者(註冊頁面)      |     |
| /api/user/:uid       | PUT              | 更新某個使用者資訊            |     |

#GET /api/login/  <a name="1"/>
傳回某人登入後的旅遊者id
##Parameter
```
{
 uid : (String),
 pwd : (String)
}
```
##Responsive   
status: 200
```
{
   id:(Int)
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
#POST /api/register/  <a name="2"/>   
新增一個旅遊者
##Parameter
```
{
    uid:(Int),
    username:(String),
    e-mail:(String),
    phone:(Int),
    birth: (Date),
    gender: (boolean),
    title: (Int),
    country: (String),
    picture:{
           pid:(Number),
           url:(String)
    }
}
```
##Responsive
status: 200
```
{
    text:(String)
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


    