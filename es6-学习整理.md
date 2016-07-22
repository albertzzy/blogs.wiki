## let const
* 增加了：词块作用域，全局变量不是全局属性
* 去掉了：变量提升
* const 如果是对象，则是指保持地址不变，但该对象的属性还是可以改变的。如果要保持属性不变，用```Object.freeze()```

## class
* 不存在变量提升，子类必须在父类之后定义
* 定义私有方法的话可以把方法提到class外面
* class内部默认采用严格模式

### 继承
```javascript
class A{}
class B extends A{}
B.__proto__ === A; //true
B.prototype.__proto__ === A.prototype; //true
/////等同于////////
Object.setPrototypeOf(B,A);
Object.setPrototypeOf(B.prototype,A.prototype);

/*其中*/
Object.setPrototypeOf = function(a,b){
  a.__proto__ = b;
  return a;
}

b = Object.create(a.prototype);
//等同于
b.prototype.__proto__ = a.prototype;

//判断一个类是否继承另一个类
Object.getPrototypeOf(ColorPoint) === Point
```

###super
* super(...args) 此时super代表父类构造函数
* super.method() super.property 此时super代表父类，super可以调用父类的实例属性和方法

### 实例的__proto__
```子类实例.__proto__.__proto__ === 父类实例.__proto__ // true```

### es6 允许继承原生构造函数
* 可以利用此特性来创建自己的数据结构

### class的getter 和 setter方法

### class的generator方法
* 该方法返回一个默认遍历器，for ...of 方法默认调用这个遍历器

### class的静态方法和静态属性

### class 的实例属性可以用等式写入类中
```javascript
class ReactCounter extends React.Component {
  state = {
    count: 0
  };
}
```
### new target 属性

### mixin 模式


## 异步处理

### promise


### generator


### async
 




