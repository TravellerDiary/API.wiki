# API結構  photo

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description           |  link |
| -------------        |-------------     | ---------             | ------- |
| /api/:did/photo/     | GET              | get the user's photo in this diary    |   
| /api/:did/photo/     | POST             | upload new photo in this diary         | 
| /api/:did/picture/:cid| DELETE           | delete some photo  in diary      |   

#GET /api/:did/photo/:cid  <a name="1"/>
get the user photo in this diary
##Parameter
```
{
 did : (Int)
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
#POST /api/:did/photo/  <a name="1"/>
upload new photo in this diary 
##Parameter
```
{
    title: (String),
    pos:(String),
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
#DELETE /api/:did/photo/:cid  <a name="1"/> 
delete some photo in diary
##Parameter
```
{
    id:cid(int)
    url:(String)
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