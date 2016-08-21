## 继承的方式

```javascript

	function Animal(){
　　　　this.species = "动物";
　　}

	function Cat(name,color){
　　　　this.name = name;
　　　　this.color = color;
　　}

```


-  构造函数绑定(使用call,apply方法)

```javascript

	function Cat(name,color){
　　　　Animal.apply(this, arguments);
　　　　this.name = name;
　　　　this.color = color;
　　}
　　var cat1 = new Cat("大毛","黄色");
　　alert(cat1.species); // 动物

```

- prototype模式

```javascript
	
	Cat.prototype = new Animal();
	Cat.prototype.constructor = Cat; 

	// 因为上一步重写了Cat.prototype,所以下一步需要将Cat.prototype.constructor重新指向Cat.否则会出现如下：

	
	//由于实例的constructor默认调用Cat.prototype.constructor
	alert(cat1.constructor === Cat.prototype.constructor); // true
	//所以
	alert(Cat.prototype.constructor === Animal); //true
	alert(cat1.constructor === Animal) //true
 
```


	所以下一句是有必要的。然后这边又牵涉到另一个问题


	** instanceof VS constuctor VS typeof **


```javascript


	function Father(){}

	function ChildA(){}
	function ChildB(){}

	var father = new Father();

	ChildA.prototype = father;
	ChildB.prototype = father;

	var childA = new ChildA();
	var childB = new ChildB();

	//没写下一句的情况
	console.log(childA instanceof ChildA); //true
	console.log(childA instanceof ChildB); //true
	console.log(childB instanceof ChildA); //true
	console.log(childB instanceof ChildB); //true
	console.log(childA instanceof Father); //true
	console.log(childA instanceof Father); //true

	console.log( childA.constructor === ChildA); //false
	console.log( childA.constructor === ChildB); //false
	console.log( childA.constructor === Father); //true
	console.log( childA.constructor === Object); //false


	//写了下一句
	console.log(childA instanceof ChildA); //true
	console.log(childA instanceof ChildB); //true
	console.log(childB instanceof ChildA); //true
	console.log(childB instanceof ChildB); //true
	console.log(childA instanceof Father); //true
	console.log(childA instanceof Father); //true

	console.log( childA.constructor === ChildA); //true
	console.log( childA.constructor === ChildB); //false
	console.log( childA.constructor === Father); //false
	console.log( childA.constructor === Object); //false
	

```	


	使用instanceof判断obj是否为Obj的实例时，并不是判断obj继承自Obj，而是判断obj是否继承自Obj.prototype。



	** typeof 的可能值: **

		-  undefined   如果变量是 Undefined 类型的

		-  boolean   如果变量是 Boolean 类型的

		-  number   如果变量是 Number 类型的

		-  string   如果变量是 String 类型的

		-  object   如果变量是一种引用类型或 Null 类型的


-  直接继承prototype

	
	```javascript

		Cat.prototype = Animal.prototype;
	　　　　Cat.prototype.constructor = Cat;

	```

	上述代码有一个问题，就是Cat.prototype.constructor 指向Cat后，Animal.prototype.constructor 也改掉了。


	```javascript

		alert(Animal.prototype.constructor); // Cat

	```

-  利用空对象作为中介


	```javascript
	
	function extend(Child, Parent) {

　　　　var F = function(){};
　　　　F.prototype = Parent.prototype;
　　　　Child.prototype = new F();
　　　　Child.prototype.constructor = Child;
　　　　Child.uber = Parent.prototype;
　　}
	
	extend(Cat,Animal);
　　var cat1 = new Cat("大毛","黄色");

　　alert(cat1.species); // 动物

	```


-  拷贝继承(多继承)
	

	```javascript

	function extend2(Child, Parent) {
　　　　var p = Parent.prototype;
　　　　var c = Child.prototype;
　　　　for (var i in p) {
　　　　　　c[i] = p[i];
　　　　}
　　　　c.uber = p;
　　}

	extend2(Cat, Animal);

	```

##  非构造函数的继承


```javascript

	var Chinese = {
　　　　nation:'中国'
　　};

	var Doctor ={
	　　career:'医生'
	};

```


- object()方法
	
	```javascript

	function object(o) {
　　　　function F() {}
　　　　F.prototype = o;
　　　　return new F();
　　}
	
	var Doctor = object(Chinese);
	Doctor.career = '医生';
	alert(Doctor.nation); //中国

	```

-  浅拷贝
	
	```javascript

	function extendCopy(p) {
　　　　var c = {};
　　　　for (var i in p) { 
　　　　　　c[i] = p[i];
　　　　}
　　　　c.uber = p;
　　　　return c;
　　}

	```
	上面的浅拷贝有一个问题：如果某个属性是数组或是对象，则拷贝的只是一个地址

- 深拷贝	
	```javascript

	function deepCopy(c,p){
		c = c || {};
		for(var i in p){
			if(p[i] && typeof p[i] === 'object'){
				c[i] = p[i].constructor === Array ? [] : {};
				deepCopy(c[i],p[i]);
			}else{
				c[i] = p[i];
			}
		}
		return c;
	}

	```


## 	__proto__ VS prototype

每一个对象都有  ```  __proto__   ```  属性，指向对应构造函数的 ```  prototype  ```  属性。

ES6 继承本质上还是基于原型的继承，因此存在如下两条继承链条：


-  子类的__proto__属性，表示构造函数的继承，总是指向父类。

-  子类prototype属性的__proto__属性，表示方法的继承，总是指向父类的prototype属性。


-  只有function才有prototype属性，普通对象没有。
-  每个对象都有__proto__ 属性


```javascript

	class A {
	}

	class B extends A {
	}

	B.__proto__ === A // true
	B.prototype.__proto__ === A.prototype // true


```







## references

-  [Javascript 继承机制的设计思想](http://www.ruanyifeng.com/blog/2011/06/designing_ideas_of_inheritance_mechanism_in_javascript.html)

-  [Javascript 面向对象编程（二）：构造函数的继承] (http://www.ruanyifeng.com/blog/2010/05/object-oriented_javascript_inheritance.html)

-  [Javascript 面向对象编程（三）：非构造函数的继承](http://www.ruanyifeng.com/blog/2010/05/object-oriented_javascript_inheritance_continued.html)

-  [Object.create](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/create)

-  [原型继承](http://www.liaoxuefeng.com/wiki/001434446689867b27157e896e74d51a89c25cc8b43bdb3000/0014344997013405abfb7f0e1904a04ba6898a384b1e925000)

-  [深入理解JavaScript原型：prototype,__proto__和constructor](http://ihardcoder.github.io/js/2015/09/09/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3JavaScript%E5%8E%9F%E5%9E%8B%EF%BC%9Aprototype,__proto__%E5%92%8Cconstructor.html)
