## createStore.js
构建了一个state层，导出了```javascript   getState,subscribe,replaceReducer,dispatch,$$observable  ```这些方法。
其中第三个参数enhancer包装createStore方法，返回一个新的createStore方法。

``` getState ``` 返回当前state对象

``` subscribe ``` 方法注册监听器，在 ``` dispatch ``` 的时候将得到执行，最后返回一个unsubscribe方法

``` dispatch ``` 方法调用当前的reducer方法返回新的state，并执行所有的监听器，最后返回接受到的action对象

``` replaceReducer ``` 替换当前的reducer方法，并dispatch一个初始化action

``` observable ```  【还不是太明白】

最后 createStore方法调用的时候会先dispatch一个初始化action


## applyMiddleware.js
改方法将各个middleWare方法都应用到``` store.dispatch ``` 方法上。返回一个新的dispatch方法。

## bindActionCreators.js

``` bindActionCreator ```  该方法返回一个方法，这个方法dispatch了一个action

``` bindActionCreators ``` 把多个actionCreator 和dispatch绑定起来

## combineReducers.js

``` combineReducers ```  该方法返回一个方法，这个方法也是个reducer，接收state和action为参数，在里面根据各个Key对应的reducer，处理各个key对应的state，返回一个新的总体的state,但是这里的比较只是用了简单比较。也就是如果一个key对应的state也是个复杂（引用）对象，则hasChanged一定是true.











