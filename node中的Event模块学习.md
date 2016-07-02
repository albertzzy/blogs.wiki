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
