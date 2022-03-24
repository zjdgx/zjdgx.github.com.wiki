## (2016/02/04)Redis在Windows下的使用
### Redis重要文件
1. redis-server.exe: 服务程序;
2. redis-check-dump.exe: 本地数据库检查;
3. redis-check-aof.exe: 更新日志检查;
4. redis-benchmark.exe: 性能测试，用以模拟同时由N个客户端发送M个 SETs/GETs 查询 (类似于 Apache 的ab 工具).

### 命令行中使用redis
- 建立连接: redis-cli.exe -h 127.0.0.1 -p 6379
- 设置一个Key并获取返回的值: `set name zjdgx`//设置name为zjdgx; `get name`//获取name: zjdgx
- 添加值到list: 
```
    lpush zjdgx-list 1
    lpush zjdgx-list 2
    lpush zjdgx-list 3
```
- 显示索引0到1的元素: `lrange zjdgx-list 0 1`
- 移除最上面的元素: `rpop zjdgx-list`
- 显示所有元素: `lrange zjdgx-list 0 -1`