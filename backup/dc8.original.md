找到dc8的主机ip

![01.png](../content/posts/dc8/01.png)

扫描端口，发现开放了22和80端口

![02.png](../content/posts/dc8/02.png)

进入网页

![03.png](../content/posts/dc8/03.png)

发现一个提交表单

![04.png](../content/posts/dc8/04.png)

提交后没有回显

![05.png](../content/posts/dc8/05.png)

发现地址后有参数，尝试使用arjun爆破参数名

![06.png](../content/posts/dc8/06.png)

查看robots.txt后发现q已经在文件中告知了

![07.png](../content/posts/dc8/07.png)

发现大多数页面因权限不足被拒绝

![08.png](../content/posts/dc8/08.png)

在页面上找到sql注入漏洞

![09.png](../content/posts/dc8/09.png)

使用sqlmap得到用户名和密码

![10.png](../content/posts/dc8/10.png)

尝试使用john破解admin密码，但跑了近一个小时没有结果

![11.png](../content/posts/dc8/11.png)

使用john的密码登录

![12.png](../content/posts/dc8/12.png)

发现可以查看之前提交的表单

![13.png](../content/posts/dc8/13.png)

尝试提交phpinfo

![14.png](../content/posts/dc8/14.png)

然而没有被解析，发现可以提交后返回的页面，且可以使用php代码

![15.png](../content/posts/dc8/15.png)

成功显示了phpinfo

![16.png](../content/posts/dc8/16.png)

写入shell，并用蚁剑连接

![17.png](../content/posts/dc8/17.png)

![18.png](../content/posts/dc8/18.png)

查找suid提权

![19.png](../content/posts/dc8/19.png)

查看exim4版本

![20.png](../content/posts/dc8/20.png)

找到对应版本的提取脚本

![21.png](../content/posts/dc8/21.png)

上传到/tmp后，修改权限并运行

![22.png](../content/posts/dc8/22.png)

提权成功，并在/root下找到flag

![23.png](../content/posts/dc8/23.png)