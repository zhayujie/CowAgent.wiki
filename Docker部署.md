### 1.修改配置

首先，修改 [Dockerfile.alpine](https://github.com/zhayujie/chatgpt-on-wechat/blob/master/docker/Dockerfile.alpine) 文件里第9行中 API_KEY 的配置

```bash
BUILD_OPEN_AI_API_KEY='YOUR OPEN AI KEY HERE'               
```

### 2.构建镜像
然后，使用docker-compose启动容器运行：

```bash
docker-compose up                  
```

如果您的环境里没有安装docker-compose，可以使用docker build方式构建Image，使用以下命令：

```bash
chmod +x build.alpine.sh           # 构建脚本添加执行权限
./build.alpine.sh                  # 构建容器，基于alpine
```

### 3.启动容器
然后，通过已构建完成的Image启动容器，执行以下命令：

```bash
docker run -it --name sample-chatgpt-on-wechat zhayujie/chatgpt-on-wechat:1.0.0-alpine        
```

同时，我们在 `docker/sample-chatgpt-on-wechat` 下提供了 Makefile 脚本，方便进入容器：
```bash
cd sample-chatgpt-on-wechat          # 进入sample-chatgpt-on-wechat目录
make run_i                           # 使用交互式方式启动容器
```

**Author:** [@limccn](https://github.com/limccn)

**详细文档:** [Docker部署](https://github.com/limccn/chatgpt-on-wechat/wiki/Docker%E9%83%A8%E7%BD%B2)