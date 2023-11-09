该文档记录 `llvmta` 工具的使用和安装

## 环境配置

仓库中默认已经提供了一份基于 `Docker` 的环境配置，位于 `.devcontainer/Dockerfile`，其为基于 `Ubuntu` 的一个镜像，打包过程会自动的安装所有的 `llvmta` 的依赖项目

### 流程

> 这里不会对 `WSL`, `Docker` 的安装进行过多的阐述，这部分的资料网上已经十分的完整，可以自行搜索，本文基于的环境是 `WSL` + `Docker Desktop`，对于非 `WSL` 的用户，`Docker` 可以参考 [Docker 官方文档](https://docs.docker.com/get-docker/)，或者自行解决依赖并自行编译安装

假设此时你已经完成了 `Docker` 的安装，那么输入 `docker ps` 应该会有类似如下的内容


```shell
CONTAINER ID   IMAGE                 COMMAND                  CREATED       STATUS        PORTS                                NAMES
```

之后任意选取一个位置，进行源码的同步，请先确保本地已经有 `git` 工具，对于常见的 `Linux` 发行版，`git` 工具都能很轻松的通过包管理工具安装，例如对 `Debian` 系，可以使用 `sudo apt-get install git -y` 来完成安装

```shell
git clone https://github.com/RTS-SYSU/llvmta.git
```

这步视网络情况而定，需要一定的时间，待完成后，进入到 `llvmta` 源码目录，执行如下命令

```shell
docker build -t llvmtadocker:latest < .devcontainer/Dockerfile
```

需要注意的是，如果缺少代理，这部可能会耗时较多，可以将 `Dockerfile` 的下面部分取消注释（即取消 `#`）来使用国内的源进行加速

```Dockerfile
# RUN sed -i 's/archive.ubuntu.com/mirrors.ustc.edu.cn/g' /etc/apt/sources.list \
#        && sed -i 's/security.ubuntu.com/mirrors.ustc.edu.cn/g' /etc/apt/sources.list
```

待打包完成后，使用 `docker image ls`，应该能看到类似如下的结果

```shell
REPOSITORY                       TAG       IMAGE ID       CREATED         SIZE
llvmtadocker                     latest    12e79619b6c3   6 weeks ago     2.75GB
```

之后，直接在 `llvmta` 源码目录下，执行如下命令，即可启动容器

```shell
docker run -i -d \
	-v `pwd`:/workspaces/llvmta:rw \
	-v `pwd`/build:/workspaces/llvmta/build:rw \
	--name llvmta llvmtadocker:latest
```

之后，使用 `docker exec -it llvmta /bin/bash` 进入到容器内部，即可进行编译和调试

需要注意的是，默认进入的用户组为 `root`，这可能会对后续的文件权限造成一定的影响，我们所使用的包中包含了一个普通用户组的用户 `vscode`，可以在进入后第一时间切换到该用户，使用 `su vscode` 即可，并进行权限的更改 `sudo chown -R $USER:$USER /workspaces/llvmta`，之后即可进行编译和调试

### 编译

> Note: 从这里开始，后续的步骤都是在上面创建好的容器中进行的，请确保容器状态是开启的，关于 `Docker` 容器的管理，请自行查阅相关资料，一些常用的命令如下

> - `docker ps` 查看容器状态
> - `docker start <container_id>/<container_name>` 启动容器
> - `docker stop <container_id>/<container_name>` 停止容器

在容器中，进入 `llvmta` 源码根目录，如果按照文档执行，那么应该是 `/workspaces/llvmta`，之后执行如下命令

```shell
./config.sh dev
```

请确保上述过程执行过程中没有失败情况，这步需要下载 `clang` 以及 `llvm` 的源码，如果下载失败，请检查网络情况，或者使用代理

这步完成后，进入 `build` 目录，使用如下指令（二选一）

```shell
ninja -j4
# 或者
ninja -j`nproc`
```

在我们的测试中，大于 4 个线程的编译往往会出现错误，你可以先使用后者进行编译，如果出现错误，再使用前者进行编译

### 和 VSCode 的交互

项目中已经默认配置好了与 `VSCode` 的调试器进行交互的部分，你所需要的只是安装一些 `VSCode` 和容器相关的插件，如下

![](./image/extension.png)

以及 `C/C++` 的扩展来启用 `VSCode` 的调试器支持

之后参考下图，选择 `Attach Visual Studio Code`，便可以进入容器环境

![](./image/usage.png)
