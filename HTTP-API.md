## HTTP API
#### [GET] /api/tasks 任务列表
response:
```
{
  "status":"success",
  "msg":"成功",
  "data":[
    {
      "name":"xxx",
      "type":"static",
      "running":true,
      "last_updat":"1970-01-01 08:00:00",
      "data":["test", 0]
    },
    ...
  ]
}
```
#### [GET] /api/task/\<name\> 任务详情
response:
```
{
  "status":"success",
  "msg":"成功",
  "data":
    {
      "name":"xxx",
      "type":"static",
      "running":true,
      "last_updat":"1970-01-01 08:00:00",
      "data":["test", 0]
      "raw":"......."    # 任务的原始配置
    }
}
```
#### [POST] /api/tasks 新增在线任务
仅支持`static` 任务，请求格式同任务配置文件，对在线任务会在其任务名前添加`online_`前缀。

request body:
```
[
    {
        "name":"test",
        "type":"static",
        "interval":300,
        "startup_data":[ ... ],
        "source":{ ... },
        "data":[ ... ],
        "condition":[ ... ],
        "push": { ... }
    }
]
```
response:
```
{
  "status":"success",
  "msg":"新增任务成功",
  "data":{}
}
```

#### [DELETE] /api/task/<name> 删除在线任务
仅支持删除在线任务
response:
```
{
  "status":"success",
  "msg":"删除任务成功",
  "data":{}
}
```

#### [POST] /api/task/\<name\>/running 开始/暂停任务
request body:
```
{
  "running":true # 开始  /  false # 暂停
}
```
response:
```
{
  "status":"success",
  "msg":"任务已开始",
  "data":{}
}
```
#### [POST] /api/task/\<name\>/clear 清空历史数据
response:
```
{
  "status":"success",
  "msg":"清理历史数据成功",
  "data":{}
}
```
#### [POST] /api/reload 重载任务配置
重载后在线任务将被删除
response:
```
{
  "status":"success",
  "msg":"重载成功",
  "data":{}
}
```