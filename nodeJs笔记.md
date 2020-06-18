## npm下载相关
直接使用npm的下载速度是很慢的，可以借助nrm切换请求下载的服务器来提升速度（安装命令中加sudo的，是为防止报错提示权限不足）

- 全局下载安装crm：`sudo npm install nrm -g`
- 查看可用的下载地址列表：`nrm ls`（带 * 的为当前默认使用的）
- 切换到其他下载地址：如 `nrm use taobao`
- 下载安装包：如 `sudo npm install gulp`
    