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