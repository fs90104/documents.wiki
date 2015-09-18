#外部接口
### 1、游戏列表 

`说明`:

* 查询游戏列表

`请求方式`:

* post

`URL`:

* http//domain/gameinfo/gamelist

`返回示例(json)`:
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

`返回字段`:
* status: int类型，返回0失败1成功
* gname：string类型，返回游戏名
* gid：int类型，返回游戏id
* gtag：string类型，返回游戏标示

### 2、游戏服务器列表

`说明`:

* 查询游戏服务器列表

`请求方式`:

* post

`URL`:

* http//domain/gameinfo/serverlist

`请求参数`:
* gid：int类型，游戏id

`返回示例(json)`:
>{"data":[{"sname":"1111","surl":"fyws.mokylin.com/1","sid":1},{"sname":"2222","surl":"fyws.mokylin.com/2","sid":2},{"sname":"3333","surl":"fyws.mokylin.com/3","sid":3}],"status":1}

`返回参数`:
* status: int类型，返回0失败1成功
* sid: int类型，返回服务器id
* sname: string类型，返回服务器名称
* surl: string类型，返回服务器url

### 3、最新游戏列表

`说明`:

* 查询游戏列表，按开服时间倒序排列

`请求方式`:

* post

`URL`:

* http//domain/gameinfo/newgame

`返回示例(json)`:
>{"data":[{"gid":3,"gtag":"lqzg","gname":"龙骑战歌"},{"gid":2,"gtag":"gjqt","gname":"古剑奇谭"},{"gid":1,"gtag":"fyws","gname":"风云无双"}],"status":1}

`返回参数`:
* status: int类型，返回0失败1成功
* gname：string类型，返回游戏名
* gid：int类型，返回游戏id
* gtag：string类型，返回游戏标示

### 4、最新游戏服务器列表

`说明`:

* 查询最新游戏服务器列表，每个游戏返回一个最新开服的服务器信息

`请求方式`:

* post

`URL`:

* http//domain/gameinfo/newgameserver

`返回示例(json)`:
>{"data":[{"gid":1,"sname":"3333","gname":"风云无双","sid":3},{"gid":2,"sname":"2222","gname":"古剑奇谭","sid":2}],"status":1}

`返回参数`:
* status: int类型，返回0失败1成功
* gid: int类型，返回游戏id
* gname: string类型，返回游戏名
* sid: int类型，返回服务器id
* sname: string类型，返回服务器名称

### 5、游戏服务器列表

`说明`:

* 查询游戏服务器列表

`请求方式`:

* post

`URL`:

* http//domain/gameinfo/recentserver

`返回示例(json)`:
>{"data":[{"gid":1,"sname":"3333","gname":"风云无双","sid":3},{"gid":2,"sname":"2222","gname":"古剑奇谭","sid":2}],"status":1}

`返回参数`:
* status: int类型，返回0失败1成功
* gid: int类型，返回游戏id
* gname: string类型，返回游戏名
* sid: int类型，返回服务器id
* sname: string类型，返回服务器名称

