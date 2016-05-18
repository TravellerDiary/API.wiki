# API結構  photo

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description           | 
|--------------------|-------------------|------------------
| /api/:did/photos/   | GET              | 取得所有日記照片    |   
| /api/:uid/:did/photos/     | POST             | 新增某用戶日記照片         | 
| /api/:did/photos/:cid| DELETE           |刪除日記照片 |   
|/api/:uid/:pid/:did/photos/|GET           |取得某用戶日記照片|

#GET /api/:did/photos/ <a name="1"/>
取得所有日記照片
##Parameter
```
{

}
```
##Responsive   
status: 200
```
{
    cid:(Int),
    title: (String),
    pos:(String),/*位置*/
    url:(String)
    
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
#POST /api/:uid/:did/photos/  <a name="1"/>
upload new photo in this diary 
##Parameter
```
{
    title: (String),
    pos:(String),/*位置*/
    url:(String)
}
```
##Responsive   
status: 200
```
{
    cid:(Int),
    did:(int),
    title: (String),
    pos:(String)
    url:(String)
    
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
#DELETE /api/:uid/:did/photos/:cid  <a name="1"/> 
delete some photo in diary
##Parameter
```
{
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
# GET /api/:uid/:pid/:did/photos/ <a name="1"/>
取得某用戶日記照片
##Parameter
```
{

}
```
##Responsive   
status: 200
```
{
    cid:(Int),
    did:(Int),
    uid:(Int),
    title: (String),
    pos:(String),/*位置*/
    url:(String)
    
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