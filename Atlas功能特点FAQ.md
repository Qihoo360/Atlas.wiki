**1.Atlas是否支持多字符集？**

对多字符集的支持是我们对原版MySQL-Proxy的第一项改进，符合国情是必须的。并且支持客户端在连接时指定默认字符集。

**2.Atlas是否支持事务操作？**

支持，且处于事务状态的客户端中途退出时，Atlas会销毁该客户端使用的连接，让后台的mysql回滚事务，保证了事务的完整性。

**3.自动读写分离挺好，但有时候我写完马上就想读，万一主从同步延迟怎么办?**

SQL语句前增加 /\*master\*/ 就可以将读请求强制发往主库。在mysql命令行测试该功能时，需要加-c选项，以防mysql客户端过滤掉注释信息。

**4.主库宕机，读操作受影响么？**

在Atlas中读操作不受影响，Atlas会将读请求转发到其他还存活的从库上。但此时写请求将会失败，因为主库宕机了。

**5.检测后端DB状态会阻塞正常请求么？**

不会, atlas中检测线程是异步进行检测的，即使有db宕机，也不会阻塞主流程。在Atlas中没有什么异常会让主流程阻塞。

**6.想下线一台DB, 又不想停掉mysql server, 怎么办？**

可以通过管理接口手动上下线后端db, Atlas会优先考虑管理员的意愿。

**7.想给集群中增加一台DB, 不想影响线上正常访问可以吗？**

通过管理接口可以轻松实现。

**8.相比官方mysql-proxy, Atlas还有哪些改进？**

A: 这实在是个难以回答的问题，性能，稳定性，可靠性，易维护性，我们做过几十项的改进，下面会尽量列一些较大的改动

**9.Atlas支持mysql的prepare特性吗？**

目前Atlas部分支持prepare功能，支持java,python,PHP(PDO方式）。

**10.Altas支持多个主库的运行模式吗？**

目前还未对于Atlas后面挂接多个主库的情形进行测试过，不建议这样使用。建议使用一主一从或一主多从的模式。

**11.在使用Atlas的过程中，发现了Atlas存在的bug或者对Atlas有新的功能需求，如何反馈给开发者？**

对于用户反馈的bug，我们非常重视。欢迎用户将bug的复现的环境、步骤和运行截图发邮件至zhuchao[AT]360.cn。同时如果用户在实际的应用场景中，对Atlas有新的功能需求，也可以向我们发邮件，我们将及时回复。另外有热心网友建了QQ群326544838，开发者也已经加入，方便讨论。

**12.java程序连接Atlas出现乱码问题**

把jdbc连接中的amp;删除掉，例如：将

jdbc:mysql://10.10.10.37:3306/user_db?useUnicode=true\&amp;characterEncoding=utf-8\&amp;autoReconnect=true  
修改为：

jdbc:mysql://10.10.10.37:3306/user_db?useUnicode=true&characterEncoding=utf-8&autoReconnect=true 

**13.监控主从同步之间的延迟?**

Atlas不负责MySQL的主从同步操作，需要DBA自己管理。但热心的网友已经通过脚本实现了通过调用Atlas提供的接口，来监控主从之间的同步，并做上下线从库的操作。有需要的同学参看：

https://github.com/chenzhe07/Atlas_auto_setline

**14.java程序连接Atlas发现不能读写分离，所有的请求都发向主库，这是为什么？**

检查一下java框架，是不是默认将autocommit设置为0了，很多java框架将语句都封装在一个事务中，而Atlas会将事务请求都发向主库。

**15.Atlas有sql语句黑名单过滤机制吗？**

有的，Atlas会屏蔽不带where条件的delete和update操作，以及sleep函数。