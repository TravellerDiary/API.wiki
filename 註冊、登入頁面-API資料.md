# API結構  註冊、登入 API資料

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description                 |  link |
| -------------        |-------------     | ---------                   | ------- |
| /api/login/:id       | GET              | 傳回某人登入後的旅遊者資訊    |   [→](#1) |
| /api/register/:id    | POST             | 新增一個旅遊者               |   [→](#2)    |

#GET /api/login/:id  <a name="1"/>
傳回某人登入後的旅遊者資訊
##Parameter
```
{
 id:(Int)
}
```
##Responsive   
status: 200
```
{
    uid:(Int),
    username:(String),
    birth: (date),
    gender: (boolean),
    title: (Int),
    picture:{
           pid:(Number),
           url:(String)
    }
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


    