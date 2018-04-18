Recently has made the Spring Security related project, have a little interest on Security framework, so this article's note, Shiro - a powerful and easy-to-use Java Security framework, perform authentication, authorization, cryptography, and session management. With Shiro's easy-to-understand API, you can quickly and easily get any application from the smallest mobile application to the largest network and enterprise applications.

Above is the official version, for quick start we don't know too much information at the beginning, we only need to do a test class, and then introduce Shiro, after the basic configuration can run successfully, then we will have to obtain the security framework (preliminary).


First we define a Shiro's own Realm (user security, permissions and other configuration data carrier), that is to say we want to advance in the Realm of hard configuration corresponding user login name, password, competence, etc., and then configure the SecurityManager environment, it is the core management of Shiro, set the configuration good Realm in advance, then we use Shiro provides utility class SecurityUtil, he step SecurityManager environment need to set up, you can direct call to generate a Subject object, namely Shiro generated user object, pass the login and web object can be a validation, to verify the login information of object by the Subject or authority whether conform to, and the UsernamePasswordToken is web login information of the carrier, we will be the login information in a token, the Subject can do the corresponding login authentication, the authentication. Successful failure will return the login failure or insufficient permissions to the page.


So then we say, the Realm in the Shiro, Shiro provides IniRealm, JdbcRealm two Dao (we often use it as the Dao), IniRealm is through reading ini suffix files to configure originally, in the form of user security, access information, whereas JdbcRealm by means of reading the database, and of course we can also customize their own Realm, we need to inherit AuthorizingRealm, by rewriting the corresponding method to realize the autonomous business requirements, such as MD5 encryption, salt security encryption.


For WEB applications, we have to do after the introduction to the test class, of course, the actual WEB application to show to the deep understanding of the Shiro, Shiro inherit the Spring is not difficult, and through the test class, we also found that Shiro is actually out of Spring a framework, it does not need Spring bottom support also can normal operation.


In use for SpringMVC Shiro, we only need to configure a global Filter can, of course at the start of the SecurityManager and also to configure the Realm and so on, in the XML in the form of a Bean injection, powerful Shiro and Session Session management function, we can through our SessionManager from definition of Session management, effective time, here can be cached by Redis, but the default our SessionManager is insufficient and we can customize a to reduce the performance of the default loss (Cache query number, etc.), and the Cache management, as well as configuration, through CacheManager custom Redis Cache CacheManager can make our application performance is higher in security verification (also can consider to add a local Cache, etc. The second level Cache).


There are more Shiro features that are not explained here, such as automatic login and so on.

前段时间做了Spring Security的相关项目后，对安全框架产生了些许兴趣，所以有了这篇手记，Shiro——一个强大且易用的Java安全框架,执行身份验证、授权、密码学和会话管理。使用Shiro的易于理解的API,您可以快速、轻松地获得任何应用程序,从最小的移动应用程序到最大的网络和企业应用程序。
以上是官方的说法，对于快速入门而言我们不用一开始了解太多信息，我们只需要做一个测试类，然后引入Shiro，基本配置后能运行成功，那我们就已经入手这个安全框架了（初步）。

首先我们先自定义一个Shiro自带的Realm（用户安全数据、权限等配置载体），也就是说我们要提前在Realm中硬配置对应的用户的登录名、密码、权限范围等，接着配置SecurityManager环境，它是Shiro的核心管理层，将提前配置好的Realm设置进去，接着我们使用Shiro提供的工具类SecurityUtil，他需要设置上一步的SecurityManager环境，之后就可以直接调用生成一个Subject对象，也就是Shiro生成的用户对象，这个和web登录传过来的对象可以说是一个验证的关系，通过subject来验证登录对象的信息或权限是否符合，而UsernamePasswordToken就是web登录信息的载体，我们将登录信息放入token中，subject就可以做对应的登录验证、权限验证了。而成功失败也就会向页面返回登录成功失败或权限不足等信息啦。

那么我们接下来就来说说Shiro的Realm，Shiro提供了IniRealm、JdbcRealm两个Dao（我们就将它看成经常使用的Dao吧），IniRealm是通过读取ini后缀文件的形式去配置原本的用户安全、权限信息，而JdbcRealm则就是通过读取数据库的方式，当然我们也可以自定义自己的Realm，需要继承AuthorizingRealm，通过重写对应的方法来实现自主的业务需求，类似MD5加密、盐等安全加密功能。

对于WEB应用来说，我们入门了测试类后当然要做了实际的Web应用才能显示出对Shiro的深入了解，Shiro继承Spring并不难，而且通过测试类，我们也发现其实Shiro是脱离Spring的一个框架，它并不需要Spring的底层支持也可正常运行。

在SpringMVC使用Shiro，我们只需要配置一个全局的Filter即可，当然一开始的SecurityManager、Realm等也是要配置的，在xml中以Bean的形式注入，功能强大的Shiro还有Session会话管理的功能，我们可以通过SessionManager来自定义对Session的管理，有效时间，这里就可以通过Redis来进行缓存，不过默认的SessionManager有点不足，我们可以自定义一个来减少默认的性能损耗（缓存查询次数等），还有Cache管理，一样通过CacheManager来进行配置，自定义Redis缓存的CacheManager可以使我们的应用在安全验证时性能更高（也可以考虑加本地缓存等二级缓存）。

还有更多的Shiro功能这里就不一一讲解了，比如自动登录等等。