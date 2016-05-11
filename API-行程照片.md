# API結構  行程照片

## Base_url: 10.32.21.86:3000/

| Route One                  | HTTP verbs       | Description      |  link |
| -------------              |-------------     | ---------        | ------- |
| /api/projects/:pid/photos/:phid  | GET              | 取得所有行程照片  |  
| /api/projects/:pid/photos            | POST             | 新增一個行程遊照片    |  
| /api/:uid/projects/:pid/photos/:phid    | GET              | 取得某用戶的行程照片     | 

| /api/:uid/projects/:pid/photos/:phid    | DELETE           | 刪除一個行程遊照片| 

# GET /api/:uid/projects/:phid   <a name="1"/>
### 取得所有行程照片

##Parameter
```
{

}
```
##Responsive
status : 202
```
{
      phid :(Number),
      picture:(String),
      url:(String)
}
```   
status: 400 - 錯誤的要求
```
{  
    text:(String)
}
```
status: 401 - 拒絕存取
```
{
    text:(String)
}
```  
#POST /api/projects/:pid/photos   <a name="2"/>
###新增一個行程遊照片
#Parameter
```
{
      picture:(String),
      url:(String)
}
```
#Responsive
status: 201 -  已建立
```
{
    pid:(Number),   //將資料庫建立出來的ID 回傳給前端
    picture:(String),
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
#POST /api/:uid/projects/:pid/photos/:phid  <a name="4"/>
###取得某用戶的行程照片
#Parameter
```

```
#Responsive
status: 200 -  已確認
```
{
      phid :(Number),
      picture:(String),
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

#DELETE /api/:uid/projects/:pid/photos/:phid  <a name="4"/>
###刪除一個行程照片
#Parameter
```
{

}
```

#Responsive
status: 200 -  已確認
```
{
   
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

