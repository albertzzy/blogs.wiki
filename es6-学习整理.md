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

* ``` Promise.prototype.then() ```
* ``` Promise.prototype.catch() ``` 
* ``` Promise.all() ```
* ``` Promise.all() ```
* ``` Promise.resolve() // 返回一个新的Promise实例，该实例的状态为resolved ```
* ``` Promise.reject()  //返回一个新的Promise实例，该实例的状态为rejected ```
* ``` .done() ```
* ``` .finally() ```



### Generator

返回一个指向内部状态的指针对象（it）
通过这个方法 ``` it.next() ``` 来执行generator 内部的```yield``` 语句，知道```return```

* 与Iterator接口的关系

由于Generator函数就是遍历器生成函数，因此可以把Generator赋值给对象的Symbol.iterator属性，从而使得该对象具有Iterator接口。
``` javascript
var myIterable = {};
myIterable[Symbol.iterator] = function* () {
  yield 1;
  yield 2;
  yield 3;
};

[...myIterable] // [1, 2, 3]
```

* next方法的参数 
改参数作为上一个 ```yield``` 语句的返回值.

* for ... of 
可以自动遍历调用Generator函数时生成的Iterator对象，且此时不再需要调用next方法
js 普通对象没有遍历器方法，无法直接调用``` for... of ```,给他们加上遍历器方法就可以遍历这个对象了。
有两种方法：

方法 1:

``` javascript
function* objectEntries(obj) {
  let propKeys = Reflect.ownKeys(obj);

  for (let propKey of propKeys) {
    yield [propKey, obj[propKey]];
  }
}

for (let [key, value] of objectEntries(jane)) {
  console.log(`${key}: ${value}`);
}
``` 

方法 2:

``` javascript
jane[Symbol.iterator] = objectEntries;

for (let [key, value] of jane) {
  console.log(`${key}: ${value}`);
}
```

* Generator.prototype.throw()
用这个方法throw的错误，优先在内部捕获，然后再外部捕获。
用trow命令的错误，只能在外部捕获。

* Generator.prototype.return() 
可以返回给定的值，并且终结遍历Generator函数。
如果Generator函数内部有try...finally代码块，那么return方法会推迟到finally代码块执行完再执行。

*  ``` yield*  ``` 语句
用来在一个Generator函数里面执行另一个Generator函数。(``` * ```表明它返回的是一个遍历器对象),即：任何数据结构只要有Iterator接口，就可以被```  yield*  ```遍历。
如果yield语句后面的参数，是一个具有遍历器接口的对象，yield会遍历这个对象，再往下执行。
利用Generator函数，可以在任意对象上部署iterator接口。


### async （Generator的语法糖）

Generator的特点：

1.数据交换:next方法返回值的value属性，是Generator函数向外输出数据；next方法还可以接受参数，这是向Generator函数体内输入数据。

2.出错的代码与处理错误的代码，实现了时间和空间上的分离，即：使用指针对象的throw方法抛出的错误，可以被函数体内的try ...catch代码块捕获。

与Generator的区别：

1.内置执行器，和普通函数一样调用

2.将``` * ``` 换成 ``` async ``` ,``` yield ``` 换成 ``` await ```

3.返回值是Promise对象


其中``` await ``` 是``` then ``` 命令的语法糖，async内部return的值会变成then方法调用的参数
当函数执行的时候，一旦遇到await就会先返回，等到触发的异步操作完成，再接着执行函数体内后面的语句。
要让多个await同时触发，可以这样写：

写法一：

``` javascript 
let [foo, bar] = await Promise.all([getFoo(), getBar()]);
```

写法二：

``` javascript
let fooPromise = getFoo();
let barPromise = getBar();
let foo = await fooPromise;
let bar = await barPromise; 
```

继发执行的写法：

``` javascript 
let foo = await getFoo();
let bar = await getBar();
```

??注意点?? 

async 中一个await 后面的Promise变为Reject了会导致下一个await无法执行，所以，最好把``` await ``` 放在 ``` try...catch ``` 中。
或者后面加个``` .catch ```

```javascript
async function f() {
  try {
    await Promise.reject('出错了');
  } catch(e) {
  }
  return await Promise.resolve('hello world');
}

f()
.then(v => console.log(v))

```

或者

```javascript
async function f() {
  await Promise.reject('出错了')
    .catch(e => console.log(e));
  return await Promise.resolve('hello world');
}
f()
.then(v => console.log(v))

```


## export , export default
+ 前者要加括号输出，后者不需要加括号。
+ 前者可以```  export var a =1; ```` ,后者不可以。
+ 前者不可以输出匿名函数，后者可以。

### es6 modules ,  commonjs
前者是动态引用，只要引用存在就行。 而后者是静态拷贝，外面的值变化不影响里面的值。

