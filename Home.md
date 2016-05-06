* 什么是响应链，它是怎么工作的？

  start -> main -> UIApplicationMain -> [UIApplication sendEvent] -> [TouchWindow sendEvent] -> [UIWindow sendEvent] ->

[TouchView touchesBegan]  -> [UIResponder touchsBegan] -> [MainviewController touchesBegan]

说明：TouchWindow 是UIWindow的子类，TouchView是MainViewController.view的子视图，如果touchview实现了touchBegan方法，默认就不会再往下执行了，但这里为了学习 又手动调用的 self.nextResponder touchBegin],也就是传给力touchView的父视图，即mainViewController.view 但这个view没有实现touchBegan 所以传递给了 MainviewController  因为UIViewCotroller也是继承于UIResponder的

这里事件传递 是先给UIApplication 然后给 keyWindow 然后keyWindow 遍历subView （是倒着遍历）

* 如何访问并修改一个类的私有属性？

使用KVC objectForKey来访问，用setObject ForKey来设置

* iOS Extension 是什么？能列举几个常用的 Extension 么？

  就是通知中心插件 显示在通知页面的 ，参见[这篇篇文章](https://onevcat.com/2014/08/notification-today-widget/)

* 如何把一个包含自定义对象的数组序列化到磁盘？

   ```Objective-C
   [NSKeyedArchiver archiveRootObject:myObj toFile:[NSString myObjFilePath]];
   ```

* iOS 的沙盒目录结构是怎样的？ App Bundle 里面都有什么？
 * App文件夹包括：MyApp.app、Documents文件夹、tmp文件夹、Library文件夹。
 * 我们可以将应用程序的数据文件保存在该Documents目录下。不过这些数据类型仅限于不可再生的数据，可再生的数据文件应该存放在Library/Cache目录下。
 * Library目录也会被iTunes同步，但里面的Cache文件夹不会同步。
 * tmp文件夹里面存放临时文件，不会被iCloud同步，因为里面的内容可能会被系统清理掉。

* iOS 的签名机制大概是怎样的？
  * 首先，你的证书（开发或发布证书）里面存放的是私钥，而进行代码签名需要的正是私钥，关于查看私钥很简单，点开证书左边的右三角，会展开出一条信息。如下图示：
    
   ![证书示意图](https://github.com/zfq/iOS-Developer-Interview-Questions/blob/master/imgs/codesign.png)

 * 根据上图能够看到，里面有个种类栏，值为专有密钥，既然是密钥，也就是私钥啦。这个私钥就是用来对你打包后生产的二进制文件进行签名的，

* iOS 7的多任务添加了哪两个新的 API? 各自的使用场景是什么？
  * 