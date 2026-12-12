1. #### Modifying serialized objects

   ![image-20261211204635669](../content/posts/deserialization/01.png)

   根据题干可知注入点位于cookie中，登录后使用bp拦截可以看到cookie

   ![image-20261211205450141](../content/posts/deserialization/02.png)

   对其解码后可以看到其为序列化的php对象

   ![image-20261211205548983](../content/posts/deserialization/03.png)

   将admin的值改为1，即可看到出现了管理员面板选项

   ![image-20261211210046530](../content/posts/deserialization/04.png)

   为了方便，在浏览器中更改网站cookie，进入管理员面板，删除用户即可

   ![image-20261211214521296](../content/posts/deserialization/05.png)

   ![image-20261211214610388](../content/posts/deserialization/06.png)

2. #### Modifying serialized data types

   ![image-20261211214649496](../content/posts/deserialization/07.png)

   同样登录后查看cookie解码后可以看到

   ![image-20261212031247196](../content/posts/deserialization/08.png)

   尝试将access_token改为布朗值，且值为1

   ![image-20261212031556208](../content/posts/deserialization/09.png)

   更换cookie后即可进入管理员面板

   ![image-20261212031630228](../content/posts/deserialization/10.png)

3. #### Using application functionality to exploit insecure deserialization

   ![image-20261212031801846](../content/posts/deserialization/11.png)

   登录后看到更改邮箱和头像的页面

   ![image-20261212032322741](../content/posts/deserialization/12.png)

   在未选择头像的情况下点击上传出现报错，由此可以判断使用的语言以及路径，可以推断出需要删除的文件位于/home/carlos/morale.txt

   ![image-20261212032431787](../content/posts/deserialization/13.png)

   点击删除账号并拦截，注意到cookie的信息中包含头像路径

   ![image-20261212032907329](../content/posts/deserialization/14.png)

   将其改为需要删除的文件的路径后放包即可

   ![image-20261212033626576](../content/posts/deserialization/15.png)

   ![image-20261212033654944](../content/posts/deserialization/16.png)

4. #### Arbitrary object injection in PHP

   ![image-20261212033852592](../content/posts/deserialization/17.png)

   在注释中找到文件

   ![image-20261212033828199](../content/posts/deserialization/18.png)

   根据提示在文件后加上~访问后看到源码

   ![](../content/posts/deserialization/19.png)

   可以看到在这个对象被回收时，会删除lock_file_path下的文件，所以生成一个lock_file_path为需要删除的文件的CustomTemplate的序列化内容并传入，就会在运行流程中触发删除

   ![](../content/posts/deserialization/20.png)

   ![image-20261212045324479](../content/posts/deserialization/21.png)

5. #### Exploiting Java deserialization with Apache Commons

   ![image-20261212050916712](../content/posts/deserialization/22.png)

   登录后可以看到cookie值为序列化后的java类

   ![image-20261212051027020](../content/posts/deserialization/23.png)

   使用ysoserial生成payload

   ![image-20261212060808913](../content/posts/deserialization/24.png)

   ![image-20261212060838556](../content/posts/deserialization/25.png)

   将其url编码后，使用cookie传入即可

   ![image-20261212061002691](../content/posts/deserialization/26.png)

6. #### Exploiting PHP deserialization with a pre-built gadget chain

   ![image-20261212061046279](../content/posts/deserialization/27.png)

   登录后可以看到cookie结构为一段php序列化的base64和其sha1加密

   ![image-20261212065120632](../content/posts/deserialization/28.png)

   ![image-20261212065144585](../content/posts/deserialization/29.png)

   在注释中找到phpinfo网页

   ![image-20261212063112133](../content/posts/deserialization/30.png)

   在网页中找到密钥

   ![](../content/posts/deserialization/31.png)

   上传错误的cookie可以看到框架为Symfony 4.3.6

   ![](../content/posts/deserialization/32.png)

   使用phpggc生成payload

   ![](../content/posts/deserialization/33.png)

   ![image-20261212065603812](../content/posts/deserialization/34.png)

   替换cookie后发送请求

   ![image-20261212065806091](../content/posts/deserialization/35.png)

7. 由于我不会ruby，这里跳过

8. #### Developing a custom gadget chain for Java deserialization

   ![image-20261212070610097](../content/posts/deserialization/36.png)

   在备注中找到backup目录

   ![image-20261212071250169](../content/posts/deserialization/37.png)

   其中包含2个文件

   ![image-20261212071323978](../content/posts/deserialization/38.png)

   ![image-20261212071333204](../content/posts/deserialization/39.png)

   ![image-20261212071347641](../content/posts/deserialization/40.png)

   注意到ProductTemplate类的反序列化过程中包含一个sql查询，且没有对输入进行过滤。在本地创建一个同路径，同名的类

   ![image-20261212072728539](../content/posts/deserialization/41.png)

   创建一个id为sql注入的语句的该类的对象，将其通过cookie传入即可实现sql注入攻击

   ![image-20261212074420817](../content/posts/deserialization/42.png)

   ![image-20261212074406330](../content/posts/deserialization/43.png)

   显然这里可以使用报错注入，使用报错注入获得

   ![image-20261212075951107](../content/posts/deserialization/44.png)

   ![image-20261212080002344](../content/posts/deserialization/45.png)

   ![image-20261212080405583](../content/posts/deserialization/46.png)

   ![image-20261212080337312](../content/posts/deserialization/47.png)

   ![image-20261212080618704](../content/posts/deserialization/48.png)

   ![image-20261212080631706](../content/posts/deserialization/49.png)

   使用获得的密码登录管理员账号并删除carlos用户

   ![image-20261212080803579](../content/posts/deserialization/50.png)

9. #### Developing a custom gadget chain for PHP deserialization

   ![image-20261212080846779](../content/posts/deserialization/51.png)

   在注释中找到源码文件路径

   ![image-20261212081223423](../content/posts/deserialization/52.png)

   ![image-20261212081212479](../content/posts/deserialization/53.png)

   可以看到在DefaultMap类中的调用了call_user_func可以用来执行任意函数，构造一个恶意的序列化代码上传

   ![image-20261212091145251](../content/posts/deserialization/54.png)

   ![image-20261212091248433](../content/posts/deserialization/55.png)

   ![image-20261212091305709](../content/posts/deserialization/56.png)

10. #### Using PHAR deserialization to deploy a custom gadget chain

    ![image-20261213002224661](../content/posts/deserialization/57.png)

    登录后看到一个头像上传选项，尝试上传后发现，其只接收jpg文件

    ![image-20261212181709421](../content/posts/deserialization/58.png)

    且发现头像的显示通过调用/cgi-bin/avatar.php

    ![image-20261212183026002](../content/posts/deserialization/59.png)

    在/cgi-bin下找到多个文件

    ![image-20261212183600101](../content/posts/deserialization/60.png)

    其中customtemplate.php~和blog.php~可以看到源码

    ![image-20261212183745736](../content/posts/deserialization/61.png)

    ![image-20261212183753304](../content/posts/deserialization/62.png)

    注意到在blog类的toString中直接将desc作为twig模板，而在customtemplate的销毁过程中会调用lockfilepath函数，会将参数template_file_path拼接进字符串，可以用来触发tosting，所以使用**[phar-jpg-polyglot](https://github.com/kunte0/phar-jpg-polyglot)**构造payload

    ![image-20261213001728205](../content/posts/deserialization/63.png)

    ![image-20261213001701426](../content/posts/deserialization/64.png)

    将图片上传

    ![image-20261213002021187](../content/posts/deserialization/65.png)

    使用phar访问该图片以触发反序列化

    ![image-20261213002159944](../content/posts/deserialization/66.png)

    