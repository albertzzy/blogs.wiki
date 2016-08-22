__js 阻塞页面渲染__


## 报错时的情况

1.  引用外部文件报错，没有阻塞

2.  script标签里的代码报错，没有阻塞


## 超长执行时间的情况

1.  script标签里的代码，阻塞了

2.  引用外部文件，阻塞了

3.  针对第1点，放在底部的body前面，和后面都阻塞了页面的整个的渲染


## async VS defer

__async__ :浏览器重开一个线程来异步下载js（此时不阻塞html解析），但下载完后立即执行，会阻塞html解析。而且，哪个脚本先下载完就先执行哪个脚本，所以不能保证执行顺序。最后，这个属性会提前DOMContentLoaded时间。

__defer__:也是并行下载script标签中的外部脚本（此时不阻塞html解析），等到html解析完后再执行下载的js脚本，最后才出发DOMContentLoaded。所以这种方式不会改变DOMContentLoaded时间。此方式可以保证js执行顺序。



1.  onload 是指页面可见并且其中的js执行完毕了

2.  DomContentLoaded 会被异步化的方式改变：__async__ 和 __动态插入script标签__

3.  defer不会改变DOMContentLoaded时间

4.  异步化的方式来看，__DOMContentLoaded__  和 __onload__ 时间是差很多的。

5.  defer和async都可以使得页面更早呈现


## 页面展现过程

1.  外部样式会阻塞后续脚本执行，直到外部样式加载并解析完毕。

2.  外部样式不会阻塞后续外部脚本的加载，但会阻塞外部脚本的执行。

3.  如果后续外部脚本含有async属性（IE下为defer），则外部样式不会阻塞该脚本的加载与执行

4.  对于动态创建的link标签不会阻塞其后动态创建的script的加载与执行，不管script标签是否具有async属性，但对于其他非动态创建的script，以上三条结论仍适用















## references

-  [无线性能优化：页面可见时间与异步加载](http://taobaofed.org/blog/2016/01/20/mobile-wpo-pageshow-async/)


-  [预加载技术](http://www.alloyteam.com/2015/10/prefetching-preloading-prebrowsing/)


-  [浏览器页面展现](http://www.cnblogs.com/dojo-lzz/p/3983335.html)