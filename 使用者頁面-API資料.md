# API結構  使用者頁面資料

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description           |  link |
| -------------        |-------------     | ---------             | ------- |
| /api/user/:id        | GET              | 傳回某個旅遊者的資訊    |   [→](#1) |
| /api/user/:id        | PATCH            | 更新旅遊者資訊         |   [→](#2)    |
| /api/user/:id        | DELETE           | 刪除這個旅遊者         |   [→](#3)   |

#GET /api/user/:id  <a name="1"/>
傳回某個旅遊者的資訊
##Parameter
```
{
 id : (Int)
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
#PATCH /api/user/:id    <a name="2"/>
更新旅遊者資訊
##Parameter
```
{
  id : (Int)
}
```
##Responsive
status: 200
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
#DELETE /api/user/:id    <a name="3"/>
刪除這個旅遊者
##Parameter
```
{
  id : (Int)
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