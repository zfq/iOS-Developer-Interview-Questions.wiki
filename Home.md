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
  * 在iOS6和之前的系统中，系统在用户退出应用后，如果应用正在执行后台任务的话，系统会保持活跃状态直到后台任务完成或者是超时以后，才会进入真正的低功耗休眠状态。
  * 作者：李乐佳
	链接：https://m.zhihu.com/question/21175513/answer/17488013
	来源：知乎
	著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

	fetch：如果应用程序需要从网络中有规律的下载新数据，那么现在可以通过向系统注册一下，使新数据的下载操作可以定期的被唤醒或者启动以在后台进行下载。注册方法为：在程序的Info.plist中，将UIBackgroundModes键值设置为fetch，然后在app delegate中，使用方法setMinimumBackgroundFetchInterval:来设置下载新数据操作之间的最小时间间隔。另外，必须在app delegate中实现application:performFetchWithCompletionHandler:方法以执行任意的下载。
	remote-notifaction：在iOS7之前，程序中使用的推送通知是用来给用户推送新的消息，而有新的消息到达时，如果需要获得消息相关更多内容时，还需要用户启动相应的程序，以在程序中获取新的消息内容，而现在在iOS7中，通过推送通知，可以启动一个后台下载操作任务。要使用这种模型，只需要将程序Info.plist文件中的UIBackgroundModes键值设置为remote-notification，然后在app delegate中实现application:didReceiveRemoteNotification:fetchCompletionHandler: 方法。
	无论是fetch或remote-notification后台执行模型，在适当的时机，都有可能被启动或者从休眠（suspended）状态转移到后台状态。就拿fetch后台模型来说，系统会根据当前可用的信息来来决定启动或者唤醒程序的最佳时机。例如，当网络条件不错，或者设备已经被唤醒的时候，会启动或唤醒程序以执行程序的fetch后台操作。再来看看remote-notification后台执行模型——当有一条新的推送通知到达设备时（在通知用户之前），程序可以先去下载新的消息内容，当内容都准备好之后，就可以通知用户了——可见，对于remote-notification后台执行模型，可以让用户把注意力都集中在内容上，这也符合本文开头提到的iOS7设计重心。
	在程序中，处理后台下载数据时，应用使用NSURLSession类。这个类对已有的NSURLConnection类进行了改进——针对初始化和处理NSURLRequest对象，提供了一个简单的、基于任务的接口。单个NSURLSession对象可以初始化多个下载和上传任务，并且通过它的delegate，可以处理来此服务器的任意身份认证请求。
	关于多任务的更多内容，在随后的博文中，笔者会进行详细的介绍，读者也可以查阅iOS App Programming Guide中的“App States and Multitasking”。

* Objective-C 的 class 是如何实现的？Selector 是如何被转化为 C 语言的函数调用的？
	``` C
	struct objc_class {
	    Class isa  OBJC_ISA_AVAILABILITY;

	#if !__OBJC2__
	    Class super_class                                        OBJC2_UNAVAILABLE;
	    const char *name                                         OBJC2_UNAVAILABLE;
	    long version                                             OBJC2_UNAVAILABLE
	    long info                                                OBJC2_UNAVAILABLE;
	    long instance_size                                       OBJC2_UNAVAILABLE;
	    struct objc_ivar_list *ivars                             OBJC2_UNAVAILABLE;
	    struct objc_method_list **methodLists                    OBJC2_UNAVAILABLE;
	    struct objc_cache *cache                                 OBJC2_UNAVAILABLE;
	    struct objc_protocol_list *protocols                     OBJC2_UNAVAILABLE;
	#endif

	} OBJC2_UNAVAILABLE;
	/* Use `Class` instead of `struct objc_class *` */
	```
  