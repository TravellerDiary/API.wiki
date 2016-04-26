# API結構  行程遊資料

## Base_url: 10.32.21.86:3000/

| Route One            | HTTP verbs       | Description      |  link |
| -------------        |-------------     | ---------        | ------- |
| /api/projects        | GET              | 取得所有的行程遊  |  [→](#1) |
| /api/projects        | POST             | 新增一個行程遊    |   [→](#2)    |
| /api/projects/:id    | PUT              | 修改一個行程遊      |  [→](#3)   |
| /api/projects/:id    | DELETE           | 刪除一個行程遊      |  [→](#4)   |

# GET /api/projects  <a name="1"/>
### 取得全部的行程遊

##Parameter
```
{

}
```
##Responsive
status : 202
```
{
    projects:[
       {
           pid: (Number),
           title:(String),
           startDate:(String),
           endDate:(String)
      },
      { ... }
   ]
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
#POST /api/projects  <a name="2"/>
###新增一個行程
#Parameter
```
{
    title:(String)
    startDate:(String),
    endDate:(String)
}
```
#Responsive
status: 201 -  已建立
```
{
    pid:(Number),   //將資料庫建立出來的ID 回傳給前端
    title:(String),
    startDate(String),
    endDate:(String)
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
#PUT /api/projects/:pid <a name="3"/>
###更改一個行程
#Parameter
```
{
    title:(String)
    startDate:(String),
    endDate:(String)
}
```
#Responsive
status: 200 -  已確認
```
{
    pid:(Number),   //將資料庫建立出來的ID 回傳給前端
    title:(String),
    startDate(String),
    endDate:(String)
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
#DELETE /api/projects/:pid  <a name="4"/>
###刪除一個行程
#Parameter
```
{
   pid:(Number)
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


