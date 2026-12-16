1. #### File path traversal, simple case

   ![image-20261216215706887](../content/posts/path-traversal/01.png)

   从题干可以得知，在产品图片显示中存在路径穿越漏洞，任意查看一张图片

   ![image-20261216220522139](../content/posts/path-traversal/02.png)

   发现其使用filename参数传入文件名，尝试将其改为../../../../../etc/passwd后显示为出错的图片

   ![image-20261216220831264](../content/posts/path-traversal/03.png)

   在bp的流量历史中看到文件内容

   ![image-20261216221005346](../content/posts/path-traversal/04.png)

   同时在测试中发现其目录深度为3

   ![image-20261216221047027](../content/posts/path-traversal/05.png)

   ![image-20261216221101511](../content/posts/path-traversal/06.png)

2. #### File path traversal, traversal sequences blocked with absolute path bypass

   ![image-20261216221138665](../content/posts/path-traversal/07.png)

   根据题干，在参数中传入/etc/passwd，得到文件内容

   ![image-20261216221436590](../content/posts/path-traversal/08.png)

3. ####  File path traversal, traversal sequences stripped non-recursively

   ![image-20261216221504729](../content/posts/path-traversal/09.png)

   根据题干得知，这一题会对用户输入进行处理，测试后发现，其会将../替换为空

   ![image-20261216232017227](../content/posts/path-traversal/10.png)

   但仅进行一次匹配

   ![image-20261216231904349](../content/posts/path-traversal/11.png)

   由此生成对应的payload`....//....//....//etc/passwd`，成功访问

   ![image-20261216232206368](../content/posts/path-traversal/12.png)

4. #### File path traversal, traversal sequences stripped with superfluous URL-decode

   ![image-20261216232244047](../content/posts/path-traversal/13.png)

   根据题干，其会拦截目录穿越，但会在这之后进行一处url解码，所以对请求进行url编码，由于访问时会自动进行一次解码，所以进行两次编码

   ![image-20261216232634446](../content/posts/path-traversal/14.png)

   成功读取目标文件

   ![image-20261216232704331](../content/posts/path-traversal/15.png)

5. #### File path traversal, validation of start of path

   ![image-20261216232758427](../content/posts/path-traversal/16.png)

   从题干以及题目内容可以看出参数使用了绝对路径，且只允许特定目录开头的路径

   ![image-20261216233038209](../content/posts/path-traversal/17.png)

   ![image-20261216233109103](../content/posts/path-traversal/18.png)

   所以使用/var/www/images/开头，并使用目录穿越退回根目录

   ![image-20261216233315255](../content/posts/path-traversal/19.png)

6. #### File path traversal, validation of file extension with null byte bypass

   ![image-20261216233346424](../content/posts/path-traversal/20.png)

   这一题只允许通过特地文件后缀的文件

   ![image-20261216233754692](../content/posts/path-traversal/21.png)

   所以在文件名后添加%00.jpg以绕过检测，成功读取到文件

   ![image-20261216233916679](../content/posts/path-traversal/22.png)



