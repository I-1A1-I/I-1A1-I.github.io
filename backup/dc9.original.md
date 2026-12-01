找到dc9的ip地址

![01.png](../content/posts/dc9/01.png)

扫描端口发现开放了22端口和80端口

![02.png](../content/posts/dc9/02.png)

浏览器访问

![03.png](../content/posts/dc9/03.png)

找到一处搜索栏

![04.png](../content/posts/dc9/04.png)

尝试输入'--+，发现返回了所有内容![05.png](../content/posts/dc9/05.png)

使用sqlmap测试

![06.png](../content/posts/dc9/06.png)

![07.png](../content/posts/dc9/07.png)

使用sqlmap进一步获得数据

![08.png](../content/posts/dc9/08.png)

![09.png](../content/posts/dc9/09.png)

![10.png](../content/posts/dc9/10.png)

![11.png](../content/posts/dc9/11.png)

![12.png](../content/posts/dc9/12.png)

![13.png](../content/posts/dc9/13.png)

任意组合后全部无法登录

![14.png](../content/posts/dc9/14.png)

查看staff库

![15.png](../content/posts/dc9/15.png)

找到admin的密码的md5值

![16.png](../content/posts/dc9/16.png)

尝试使用john破解失败

![17.png](../content/posts/dc9/17.png)

询问ai得到原值

![18.png](../content/posts/dc9/18.png)

登录后发现左下角出现FIle does not exist![19.png](../content/posts/dc9/19.png)

怀疑存在文件包含漏洞，多次尝试后，结合目录扫描的结果，得知其包含的根目录位于http://192.168.72.139/includes/下，通过在之前添加../可以访问其他目录下的文件

![20.png](../content/posts/dc9/20.png)

![21.png](../content/posts/dc9/21.png)

找到配置文件

![22.png](../content/posts/dc9/22.png)

尝试访问access.log失败

![23.png](../content/posts/dc9/23.png)

使用hydra使用之前得到的用户名和密码爆破ssh，得到3个内容

![24.png](../content/posts/dc9/24.png)

登录3个用户尝试查找suid和sudo -l 结果相同，均没有看利用的点

![25.png](../content/posts/dc9/25.png)

![26.png](../content/posts/dc9/26.png)

![27.png](../content/posts/dc9/27.png)

尝试在/tmp/1.php下写入phpinfo，发现依然无法包含

![28.png](../content/posts/dc9/28.png)

多次尝试后再/home/janitor下找到隐藏文件

![29.png](../content/posts/dc9/29.png)

找到一组密码

![30.png](../content/posts/dc9/30.png)

用这组密码结合之前得到的用户名进行爆破得到一个新的账号

![31.png](../content/posts/dc9/31.png)

发现fredf用户可以无需密码的情况下sudo使用/opt/devstuff/dist/test/test

![32.png](../content/posts/dc9/32.png)

在/opt/devstuff下找到test的源代码，发起其会将第一个文件里的内容复制进第二个文件

![33.png](../content/posts/dc9/33.png)

将/tmp中写入的payload写入网页根目录下

![34.png](../content/posts/dc9/34.png)

使用蚁剑成功连接![35.png](../content/posts/dc9/35.png)

尝试建立反弹shell但没有nc

![36.png](../content/posts/dc9/36.png)

suid和sudo均没有比其他账号更多的内容

![37.png](../content/posts/dc9/37.png)

改为尝试添加ssh密钥以登录root，先生成一个ssh密钥

![38.png](../content/posts/dc9/38.png)

将密钥写入/tmp/ssh中

![39.png](../content/posts/dc9/39.png)

![40.png](../content/posts/dc9/40.png)

尝试使用test写入失败

![41.png](../content/posts/dc9/41.png)

改为尝试添加用户，先使用openssl生成密码

![42.png](../content/posts/dc9/42.png)

将密码拼接进完整的passwd的格式中输入到p

![43.png](../content/posts/dc9/43.png)

使用test将内容写入/etc/passwd中，之后切换用户成功

![44.png](../content/posts/dc9/44.png)

在/root下找到flag

![46.png](../content/posts/dc9/46.png)









