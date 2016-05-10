# API結構  行程遊資料

## Base_url: 10.32.21.86:3000/

| Route One                  | HTTP verbs       | Description      |  link |
| -------------              |-------------     | ---------        | ------- |
| /api/:uid/projects         | GET              | 取得某使用者所有的行程遊  |  [→](#1) |
| /api/:uid/projects         | POST             | 新增一個行程遊    |   [→](#2)    |
| /api/:uid/projects/:pid    | PUT              | 修改一個行程遊      |  [→](#3)   |
| /api/:uid/projects/:pid    | DELETE           | 刪除一個行程遊      |  [→](#4)   |

# GET /api/:uid/projects  <a name="1"/>
### 取得某使用者的全部行程遊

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
           endDate:(String),
           picture:(String),
           diarys:[{
               did:(Number),
               title:(String),
               date:(String),
               content:(String),
               picture:(String),
               tag:[{
                       description:(String),
                       money:(Number)
               }],
               isLock:(Boolean)
           }],[{.....}]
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
#POST /api/:uid/projects  <a name="2"/>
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
    endDate:(String),
    picture:(String)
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
#PUT /api/:uid/projects/:pid <a name="3"/>
###修改一個行程
#Parameter
```
{
    title:(String)
    startDate:(String),
    endDate:(String),
    picture: (String)
}
```
#Responsive
status: 200 -  已確認
```
{
    title:(String),
    startDate(String),
    endDate:(String),
    picture:(String)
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
#DELETE /api/:uid/projects/:pid  <a name="4"/>
###刪除一個行程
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


