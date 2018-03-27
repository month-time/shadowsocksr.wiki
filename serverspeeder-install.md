# 锐速的安装与配置
-----

## 适用环境 

* 系统支持：CentOS 6+，Debian 7+，Ubuntu 12+
* 虚拟技术：KVM，Xen，VMware
* 内存要求：≥ 128M

## 内核检测

```bash
uname -r
```

返回的结果即内核版本，然后[到这里](https://www.91yun.co/serverspeeder91yun)查看是否支持。

## 一键脚本安装锐速

```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/91yun/serverspeeder/master/serverspeeder.sh && bash serverspeeder.sh
```

### 相关命令

**启动：** `/serverspeeder/bin/serverSpeeder.sh start`

**停止：** `/serverspeeder/bin/serverSpeeder.sh stop`

**重启：** `/serverspeeder/bin/serverSpeeder.sh restart`

**状态：** `/serverspeeder/bin/serverSpeeder.sh status`

**卸载：** `chattr -i /serverspeeder/etc/apx* && /serverspeeder/bin/serverSpeeder.sh uninstall -f`

### 参数配置

锐速的配置文件一般位于`/serverspeeder/etc/config`

使用`vi`打开后找到`initialCwndWan`这一参数，其值根据本机与 VPS 的延迟来调整，如延迟为 200ms，那么 200 / 2.5 = 80，即值设置为 80。

***注：修改完配置后需重启锐速才能生效。***

