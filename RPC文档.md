## 概述
本项目用于深入研究rpc原理，若是用于项目请优先选择已有的开源框架(dubbo,grpc)
![架构](https://github.com/xuanyangyang/rpc/blob/master/images/rpc%E6%9E%B6%E6%9E%84.png)

## 注册中心
注册中心负责服务发现与注册，目前提供redis，zookeeper两种注册中心
### redis
简单使用，只启用redis，则默认地址为redis://127.0.0.1:6379
```
# rpc配置
rpc:
  #  注册中心配置
  registry:
    #    redis 配置
    redis:
      #      是否启用
      enable: true
```

如需自定义redis地址，设置address属性
```
# rpc配置
rpc:
  #  注册中心配置
  registry:
    #    redis 配置
    redis:
      #      是否启用
      enable: true
      #      redis地址
      address: redis://127.0.0.1:8888
```

如需更详细的控制设置configPath属性，该属性设置一个redisson配置文件路径
```
# rpc配置
rpc:
  #  注册中心配置
  registry:
    #    redis 配置
    redis:
      #      是否启用
      enable: false
      #      redis配置文件路径
      configPath: redis.yml
```
redis.yml样例
```
singleServerConfig:
  address: "redis://127.0.0.1:6379"
```
更多redisson配置详情看[redisson wiki](https://github.com/redisson/redisson/wiki)
### zookeeper

## 负载均衡
