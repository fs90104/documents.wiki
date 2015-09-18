#外部接口
###1、游戏列表 
`请求方式`:

* post

`URL`:

* http//domain/gameinfo/gamelist

`返回示例`:
>{
   "data":[
     {
         "gname":"风云无双",
         "gid":1,
        "gtag":"fyws",
      },
     {
         "gname":"古剑奇谭",
         "gid":2,
         "gtag":"gjqt",
      }
   ],
   "status":1
}

`返回字段说明`:
* status: int类型，返回0失败1成功
* gname：string类型，返回游戏名
* gid：int类型，返回游戏id
* gtag：string类型，返回游戏标示

