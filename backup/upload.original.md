1. #### Remote code execution via web shell upload

   ![image-20261216013554546](../content/posts/upload/01.png)

   登录后发现一个头像上传功能

   ![image-20261216013812170](../content/posts/upload/02.png)

   更具题目要求构建恶意文件

   ![image-20261216014025689](../content/posts/upload/03.png)

   通过头像功能上传文件

   ![image-20261216014056367](../content/posts/upload/04.png)

   访问给文件，获得信息

   ![image-20261216014122824](../content/posts/upload/05.png)

2. #### Web shell upload via Content-Type restriction bypass

   ![image-20261216014248432](../content/posts/upload/06.png)

   登录后页面与第一题相同

   ![image-20261216014326681](../content/posts/upload/07.png)

   尝试上传文件被拦截

   ![image-20261216014355414](../content/posts/upload/08.png)

   在bp中拦截请求，并将Content-Type改为image/jpeg

   ![image-20261216015944360](../content/posts/upload/09.png)

   放包后上传成功

   ![image-20261216020001605](../content/posts/upload/10.png)

   访问该文件，读取信息

   ![image-20261216020040638](../content/posts/upload/11.png)

3. #### Web shell upload via path traversal

   ![image-20261216020114400](../content/posts/upload/12.png)

   登录后尝试上传文件成功，但发现未被解析

   ![image-20261216020318087](../content/posts/upload/13.png)

   大概率该路径下的文件不会被解析，结合题干使用目录穿越。bp拦截请求，并将文件名改为../test.php

   ![image-20261216020645923](../content/posts/upload/14.png)

   上传成功，但路径没有变

   ![image-20261216020708363](../content/posts/upload/15.png)

   尝试在对文件名进行url编码

   ![image-20261216021114486](../content/posts/upload/16.png)

   放包后发现目录穿越成功，在/file/test.php中读取到信息

   ![image-20261216021208225](../content/posts/upload/17.png)

   ![image-20261216021316596](../content/posts/upload/18.png)

4. #### Web shell upload via extension blacklist bypass

   ![image-20261216021548827](../content/posts/upload/19.png)

   尝试上传文件被拦截

   ![image-20261216031555261](../content/posts/upload/20.png)

   尝试后发现拦截的是文件后缀

   ![image-20261216031643283](../content/posts/upload/21.png)

   结合提示，生成并上传一个.htaccess文件，将指定的后缀的文件解析为php

   ![image-20261216031825314](../content/posts/upload/22.png)

   ![image-20261216031839020](../content/posts/upload/23.png)

   上传成功后查看之前上传的test.123，发现被成功解析

   ![image-20261216031921353](../content/posts/upload/24.png)

5. #### Web shell upload via obfuscated file extension

   ![image-20261216032001459](../content/posts/upload/25.png)

   尝试上传文件，发现被拦截

   ![image-20261216032034975](../content/posts/upload/26.png)

   结合题目提示，bp拦截并将文件名改为test.php%00.jpg

   ![image-20261216032239762](../content/posts/upload/27.png)

   文件上传成功

   ![image-20261216032201591](../content/posts/upload/28.png)

   在avatars/test.php下找到文件

   ![image-20261216032302980](../content/posts/upload/29.png)

6. #### Remote code execution via polyglot web shell upload

   ![image-20261216032504297](../content/posts/upload/30.png)

   尝试上传文件，被拦截

   ![image-20261216032641998](../content/posts/upload/31.png)

   结合返回和题干，上传一张真正的图片，并将中间一部分内容替换为payload，并将文件后缀改为php

   ![image-20261216033209551](../content/posts/upload/32.png)

   上传成功

   ![image-20261216033228241](../content/posts/upload/33.png)

   访问上传的文件得到数据

   ![image-20261216033431811](../content/posts/upload/34.png)

7. #### Web shell upload via race condition

   ![image-20261216034808378](../content/posts/upload/35.png)

   结合题目和提示，说明这题需要使用条件竞争，其中提示给出了相关功能的代码。可以看到，文件会被先上传至服务器，之后重命名为随机名字，再检测是否违规。只要在上传之后，改名之前进行访问，就可以读取到数据。出于方便，以及之后的可以复用性，使用AI生成一个不断尝试的脚本

   ![image-20261216045531973](../content/posts/upload/36.png)

   利用该脚本不断尝试访问上传后的路径

   ![image-20261216050021826](../content/posts/upload/37.png)

   开启后多次尝试上传文件，直到获得读数

   ![image-20261216050048923](../content/posts/upload/38.png)

   

   

   

   