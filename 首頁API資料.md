# API結構  首頁資料

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description                             |  link |
| -------------        |-------------     | ---------                               | ------- |
| /api/hotTourist      | GET              |傳回6個這季節熱門的旅遊行程ID、Title及行程開頭圖片URL   |   [→](#1) |


#GET /api/hotTourist   <a name="1"/>
傳回6個這季節熱門的旅遊行程ID、Title及行程開頭圖片URL
##Parameter
```
{
 
}
```
##Responsive   
status: 200
```
{[{
    pid:(Number),      //projectID
    title:(String),
    picture:{
           url:(String)
    },
   {
    pid:(Number),
    title:(String),
    picture:{
           url:(String)
    },
   {
    pid:(Number),
    title:(String),
    picture:{
           url:(String)
    },
   {
    pid:(Number),
    title:(String),
    picture:{
           url:(String)
    },
   {
    id:(Number),
    title:(String),
    picture:{
           url:(String)
    },
   {
    id:(Number),
    title:(String),
    picture:{
           url:(String)
    },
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


    