# Google BBR 的安装与配置
-----

## 适用环境

* 系统支持：CentOS 6+，Debian 7+，Ubuntu 12+ 
* 虚拟技术：KVM，Xen，VMware
* 内存要求：≥ 128M

## 使用 ELRepo RPM 升级内核

为了使用 BBR，需要将 CentOS 7 的内核升级到 4.9.0，使用`uname -r`查看当前内核。

结果应该类似于：

```
3.10.0-514.2.2.el7.x86_64
```

在这里例子中，显示当前内核为 3.10.0。

***注：若内核为 4.9.0 以上，那么请直接跳到[这里](#启用-bbr)***

#### 安装 ELRepo RPM 

```bash
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
```

#### 使用 ELRepo 安装 4.9.0 内核

```bash
yum --enablerepo=elrepo-kernel install kernel-ml -y
```

确认结果：

```bash
rpm -qa | grep kernel
```

结果应该类似于：

```
kernel-ml-4.9.0-1.el7.elrepo.x86_64
kernel-3.10.0-514.el7.x86_64
kernel-tools-libs-3.10.0-514.2.2.el7.x86_64
kernel-tools-3.10.0-514.2.2.el7.x86_64
kernel-3.10.0-514.2.2.el7.x86_64
```

#### 设置默认的 grub2 启动项来启用 4.9.0 内核

显示 grub2 中的所有条目：

```bash
egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \'
```

结果应该类似于：

```
CentOS Linux (4.9.0-1.el7.elrepo.x86_64) 7 (Core)
CentOS Linux (3.10.0-514.2.2.el7.x86_64) 7 (Core)
CentOS Linux (3.10.0-514.el7.x86_64) 7 (Core)
CentOS Linux (0-rescue-bf94f46c6bd04792a6a42c91bae645f7) 7 (Core)
```

由于行数从 0 开始，可以看到 4.9.0 内核条目位于第一行，因此将 default 设置为 0：

```bash
grub2-set-default 0
```

重启系统：

```bash
shutdown -r now
```

开机后再次用`uname -r`查看当前内核，结果应该类似于：

```
4.9.0-1.el7.elrepo.x86_64
```

可以看到已经切换成了 4.9.0 内核。

## 启用 BBR

#### 修改 sysctl 配置

```bash
echo 'net.core.default_qdisc=fq' | tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_congestion_control=bbr' | tee -a /etc/sysctl.conf
sysctl -p
```

#### 确认 BBR 已启用

```bash
sysctl net.ipv4.tcp_available_congestion_control
```

结果应该类似于：

```
net.ipv4.tcp_available_congestion_control = bbr cubic reno
```

再次验证：

```bash
sysctl -n net.ipv4.tcp_congestion_control
```

输出结果：

```
bbr
```

检查内核模块是否已加载：

```bash
lsmod | grep bbr
```

结果应该类似于：

```
tcp_bbr        16384  0
```
