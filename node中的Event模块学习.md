根据观察者模型，首先自己写了一个超简单的实现。
```javascript    
function Event(){
	this.events = {};	
}
Event.prototype.on = function(eventType,callback){
	if(this.events[eventType]){
		return this;
	}

	this.events[eventType].target = this;
	this.events[eventType].callback = callback;
	this.events[eventType].type = eventType;
	
	return this;

}
Event.prototype.emit = function(eventType){
	if(!this.events[eventType]||!this.events[eventType].callback){
		return;
	}

	this.events[eventType].callback.call(this,this.events[eventType]);

}

module.exports = Event;    

```

很显然这种实在是太初始了。所以还是乖乖看下源码。

大致可以看出他有如下东西：
* get/set 了默认最大事件监听数，通过``` this._eventsCount ``` 来统计该对象的事件数
* 监听事件方法可以带参数，1，2，3或者一个数组
* 当前对象广播一个事件的时候，执行这个对象的这个事件的所有监听函数
* 增加监听的时候考虑到了监听函数执行的次序问题，可以append或者prepend监听函数
* 增加了只执行一次的事件处理（其中也包括了执行顺序）
* 除去某个事件的某个监听函数，除去摸个事件的所有监听函数
* 返回改事件的所有监听，放到一个数组里
* 返回这个对象的所有事件名称

还有些细节没怎么太明白，等之后再实现一个完整版，再说，包括引用domain来处理错误啥的。



