## fetch
Fetch 请求默认是不带 cookie 的，需要设置 fetch(url, {credentials: 'include'})

服务器返回 400，500 错误码时并不会 reject，只有网络错误这些导致请求不能完成时，fetch 才会被 reject。


## XHR

**xhr2**
    * 可以设置HTTP请求的时限。
```javascript  xhr.timeout=2000 ```

　   * 可以使用FormData对象管理表单数据。
```javascript   

var formdata = new FormData();   
formData.append('username', '张三');

```

　　 * 可以上传文件。
```javascript
   
    for (var i = 0; i < files.length;i++) {
　　　　formData.append('files[]', files[i]);
　　}

```

　　 * 可以请求不同域名下的数据（跨域请求）。
    cors 需要客户端和服务端同时支持

　　 * 可以获取服务器端的二进制数据。
    可以设置xhr.responseType来操作(blob,arraybuffer)。同时运用new Blob,new Unit8Array来重组数据

　　 * 可以获得数据传输的进度信息。
   分为下载和上传
```javascript

    xhr.onprogress = updateProgress;
　　xhr.upload.onprogress = updateProgress;

```




## reference
[xhr] (http://www.ruanyifeng.com/blog/2012/09/xmlhttprequest_level_2.html)

[fetch](https://segmentfault.com/a/1190000003810652)

