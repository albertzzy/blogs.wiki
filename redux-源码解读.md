## createStore.js
构建了一个state层，导出了```javascript   getState,subscribe,replaceReducer,dispatch,$$observable  ```这些方法。
其中第三个参数enhancer包装createStore方法，返回一个新的createStore方法。

``` getState ``` 返回当前state对象

``` subscribe ``` 方法注册监听器，在 ``` dispatch ``` 的时候将得到执行，最后返回一个unsubscribe方法

``` dispatch ``` 方法调用当前的reducer方法返回新的state，并执行所有的监听器，最后返回接受到的action对象

``` replaceReducer ``` 替换当前的reducer方法，并dispatch一个初始化action

``` observable ```  【还不是太明白】

最后 createStore方法调用的时候会先dispatch一个初始化action






