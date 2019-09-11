

很多开发者上传ipa后，收到苹果的反馈邮件说请修改应用程序info.plist文件中相关用途字符串！

意思就是需要对请求的权限进行详细说明，比如使用到了定位，相册，通讯录等权限，要把为什么使用这些权限做下详细描述!



反馈翻译截图例子！


![](http://www.applicationloader.net/blog/wp-content/uploads/2019/09/QQ%E5%9B%BE%E7%89%8720190911140458.png)


下面介绍两个常用Windows开发iOS工具的修改权限说明入口及例子！



权限描述举例说明

比如一个外卖应用，获取定位后需要展示附近的美食信息。那么，相应的定位权限描述，应当是类似“获取定位信息用于为用户提供附近的美食信息”这样的描述。



而不应当是，“获取用户当前位置信息”这种没有明确描述定位用处的信息。



HBuilderX开发工具修改入口！



打开manifest.json文件



![](http://www.applicationloader.net/blog/wp-content/uploads/2019/09/QQ%E5%9B%BE%E7%89%8720190911141053.png)



apicloud平台修改入口



![](http://www.applicationloader.net/blog/wp-content/uploads/2019/09/QQ%E5%9B%BE%E7%89%8720190911141402.png)



[分享一个iOS上架App Store详细图文流程](http://www.applicationloader.net/blog/zh/88.html)

