# 安装Docker环境

略。
（请根据您的平台和操作系统参考Docker官方说明进行安装）

# 拉取nvPress

根据Docker的命令，或UI界面，从Docker官方仓库拉取：[pandastd/nvpress](https://hub.docker.com/r/pandastd/nvpress) 即可使用。

# 运行注意事项

## 端口

nvPress的web服务运行在容器的8081端口，使用时请注意映射

## 持久化存储

为了您的数据安全，请**务必将以下文件夹从容器中映射出来**：

| 文件夹路径 | 注释 |
| ------------ | ------------ |
| /usr/src/app/nv-content | 数据和上传的媒体 |
| /usr/src/app/nv-plugins | 插件文件夹 |
| /usr/src/app/nv-themes | 主题文件夹 |

# 使用
当nvPress运行起来后，从浏览器进入后台注册管理员并开始使用：
localhost:8081/nv-admin/