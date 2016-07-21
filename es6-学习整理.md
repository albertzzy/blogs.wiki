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
```

