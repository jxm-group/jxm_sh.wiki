<iframe frameborder="no" border="0" marginwidth="0" marginheight="0" width=330 height=86 src="http://music.163.com/outchain/player?type=2&id=31445554&auto=1&height=66"></iframe>


### 记一次产品安全性能测试，非常严格
![test](http://ww2.sinaimg.cn/mw690/7cc829d3gw1f536a60ak0g205f030x6p.gif)

---------------


### 程序员离职后的代码没人敢接手
![test](http://ww4.sinaimg.cn/mw690/7cc829d3jw1e7bnqi5zy5g209m05b7wi.gif)

------------------

**[virt viewer 下载地址](https://fedorahosted.org/released/virt-viewer/)**

[编译文档 参考](http://wenku.baidu.com/link?url=r6ErwmUjNIAnhkAPbzrCMgRQBdQpL_kgZCvUDDc6IAnmiRNKjLwVoEwKg3np2ir-7LF9s3V7qc-qOVpVg08bRIydcFV4-2naBNrPFFhEC1a)


[gtk学习](http://guoyinghui2012.blog.163.com/blog/static/20871720020126294943228/)



./remote-viewer spice://192.168.8.116:5900 -f



---------------------
./configure --with-gtk=3.0 --prefix=/mcos/dvclient

libevent-dev
---------------------



# 安装产明

------

# 1. libfiletransfer:
### 文件内容

```bash
root@ec3abfa8c503:~# sudo dpkg -L libfiletransfer
/.
/usr
/usr/include
/usr/include/file_transfer_manager.h
/usr/lib
/usr/lib/libqynet.so
/usr/lib/libencrypt_file.so
/usr/lib/libfiletransfer.so
/usr/share
/usr/share/libfiletransfer-test
/usr/share/MCPClient
/usr/share/MCPClient/folder.png
/usr/share/MCPClient/log4crc
/usr/share/MCPClient/up.png
/usr/share/MCPClient/file_transfer_final.glade
/usr/share/MCPClient/down.png
/usr/share/MCPClient/file.png
```
### 安装
```
root@ec3abfa8c503:~# sudo dpkg -i --force-all libfiletransfer-x-x-x.deb
root@ec3abfa8c503:~# sudo apt-get install -f
```

> NOTE: 与 mcp-client 一同安装时需加 **--force-all**

# 2. mcp-client:
### 文件内容
```
root@ec3abfa8c503:~# dpkg -L mcp-client
/.
/usr
/usr/include
/usr/include/file_transfer_manager.h
/usr/lib
/usr/lib/libqynet.so
/usr/lib/libfiletransfer.so
/usr/bin
/usr/bin/mcp_client
/usr/share
/usr/share/MCPClient
/usr/share/MCPClient/folder.png
/usr/share/MCPClient/log4crc
/usr/share/MCPClient/toolbar.glade
/usr/share/MCPClient/up.png
/usr/share/MCPClient/file_transfer_final.glade
/usr/share/MCPClient/down.png
/usr/share/MCPClient/theme.css
/usr/share/MCPClient/MCPUI.glade
/usr/share/MCPClient/file.png
```

### 安装
```
root@ec3abfa8c503:~# sudo dpkg -i --force-all mcp-client-x-x-x.deb
root@ec3abfa8c503:~# sudo apt-get install -f
```

> NOTE: 与 libfiletransfer 一同安装时需加 **--force-all**


# 3. virt-viewer2.0 编译说明
## depends:

 - intltool
 - libxml2-dev
 - libspice-client-gtk-3.0-dev
 - libgtk-vnc-2.0-dev
 - libvirt-dev
 - mcp-client

> ***mcp-client***: 请参加 mcp-client 安装文档

```
root@ec3abfa8c503:~# ./configure
root@ec3abfa8c503:~# make && make install
```