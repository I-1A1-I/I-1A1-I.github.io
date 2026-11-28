找到dc6的ip

![01.png](../content/posts/dc6/01.png)

发现打开了22和80端口

![02.png](../content/posts/dc6/02.png)

浏览器访问网站，发现大量内容使用了http://wordy形容本机，导致大量资源无法找到

![03.png](../content/posts/dc6/03.png)

在/etc/hosts中添加dns信息

![04.png](../content/posts/dc6/04.png)

成功进入

![05.png](../content/posts/dc6/05.png)

使用wpscan爆破找到5个用户名和mark用户的密码

![06.png](../content/posts/dc6/06.png)

成功登录

![07.png](../content/posts/dc6/07.png)

在创建新内容中发现，用户没有上传权限

![08.png](../content/posts/dc6/08.png)

在监视器中发现除了mark没有其他用户的登录失败以外的记录，所以无法使用xss

![09.png](../content/posts/dc6/09.png)

找到一个ip查询域名工具

![10.png](../content/posts/dc6/10.png)

发现可以命令执行

![11.png](../content/posts/dc6/11.png)

由于输入框有字数限制使用bp抓包并修改，发送反弹shell

![12.png](../content/posts/dc6/12.png)



![13.png](../content/posts/dc6/13.png)

查找suid提权

![14.png](../content/posts/dc6/14.png)

尝试查看sudo的列表但被要求输入密码

![15.png](../content/posts/dc6/15.png)

根据提示在/home/jens下找到backups.sh

![16.png](../content/posts/dc6/16.png)

![17.png](../content/posts/dc6/17.png)

在mark目录下找到

![18.png](../content/posts/dc6/18.png)

尝试用文中提到的密码登录，但失败了

![19.png](../content/posts/dc6/19.png)

尝试用该密码登录ssh

![20.png](../content/posts/dc6/20.png)

使用sudo -l查看graham允许运行的内容

![21.png](../content/posts/dc6/21.png)

发现可以写入backups.sh，所以可以以jens的权限执行任意命令

![22.png](../content/posts/dc6/22.png)

发现jens可以以root权限使用nmap

![23.png](../content/posts/dc6/23.png)

发现nmap的版本为7.40![24.png](../content/posts/dc6/24.png)

使用nmap提权成功

![25.png](../content/posts/dc6/25.png)

获得flag

![26.png](../content/posts/dc6/26.png)