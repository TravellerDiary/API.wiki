# API結構  日記資料

## Base_url: 10.32.21.86:3000/

| Route One              | HTTP verbs       | Description      |  link     |
| -------------          |-------------     | ---------        | -------    |
| /api/:uid/:pid/diarys/        | GET             | 取得某行程遊中的所有的日記    |   [→](#1) |
| /api/:uid/:pid/diarys/        | POST            | 再某專案遊新增一個日記      |   [→](#2)    |
| /api/:uid/:pid/diarys/:did     | PUT              | 修改一個日記      |   [→](#3)   |
| /api/:uid/:pid/diarys/:did     | DELETE           | 刪除一個日記      |   [→](#4)   |
| /api/:did/picture/        | GET             | 取得某日記的所有照片    | 尚未實作 |
| /api/:did/picture/        | POST            | 新增某日記的所有照片    |  尚未實作 |
| /api/:did/picture/:cid    | DELETE          | 刪除某日記的某照片    |  尚未實作  |
#GET /api/:uid/:pid/diarys/   <a name="1"/>
取得某pid專案遊的所有日記
##Parameter
```
{
  
}
```
##Responsive   
status: 200
```
{[{
    did:(Number),
    title:(String),
    date:(String),
    content:(String),
    picture:(String),
    tag:[
      {
         description:(String),
         money:(Number)
      }
   ],
   isLock:(Boolean)
}],[{.....}]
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
#POST /api/:uid/:pid/diarys/  <a name="2"/>
warning: ((因為是在新增日記封面　所以這邊的input data不會有content出現))    
##Parameter
```
{
    title:(String),
    date:(String),
    picture:(String),    //新增日記封面照所需要的照片url
    isLock:Boolean
}
```
##Responsive
status: 200
```
{
    did:(Number),
    title:(String),
    date:(String),
    picture:(String), 
    islock:(Boolean),  //是否要鎖住
    tag:[
      {
         description:(String),
         money:(Number)
      },{}
    ]   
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
#PUT /api/:uid/:pid/diarys/:did  <a name="3"/>
更新一個日記內容
##Parameter
```
{
    title:(String), //id已經包在url 不必包在該資料裡面
    date:(String),
    content:(String),     //內容的照片的url包在該content裡
    picture:(String),    //封面照片
    isLock:(Boolean)
}
```
##Responsive
status: 200
```
{
    title:(String),
    date:(String),,
    content:(String),
    picture:(String),
    isLock:(Boolean)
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
#DELETE /api/:uid/:pid/diarys/:did  <a name="4"/>
刪除一個日記
##Parameter
```
{

}
```
##Responsive
status: 200
```
{  text:(String) }
```
status: 400
```
{  text:(String) }
```


    