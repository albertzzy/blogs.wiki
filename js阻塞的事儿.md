__js 阻塞页面渲染__


## 报错时的情况

1.  引用外部文件报错，没有阻塞

2.  script标签里的代码报错，没有阻塞


## 超长执行时间的情况

1.  script标签里的代码，阻塞了

2.  引用外部文件，阻塞了

3.  针对第1点，放在</body>前面，和后面都阻塞了页面的整个的渲染


## async VS defer

__async__ :浏览器重开一个线程来异步下载js（此时不阻塞html解析），但下载完后立即执行，会阻塞html解析。而且，哪个脚本先下载完就先执行哪个脚本，所以不能保证执行顺序。最后，这个属性会提前DOMContentLoaded时间。

__defer__:也是并行下载script标签中的外部脚本（此时不阻塞html解析），等到html解析完后再执行下载的js脚本，最后才出发DOMContentLoaded。所以这种方式不会改变DOMContentLoaded时间。



1.  onload 是指页面可见并且其中的js执行完毕了

2.  DomContentLoaded 会被异步化的方式改变：__async__ 和 __动态插入script标签__

3.  defer不会改变DOMContentLoaded时间


















## references
-  [无线性能优化：页面可见时间与异步加载](http://taobaofed.org/blog/2016/01/20/mobile-wpo-pageshow-async/)


