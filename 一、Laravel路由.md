## Laravel路由
> 1.1 默认示例

Laravel中所有路由定义在/app/Http/routes.php文件中，该文件默认定义了应用的首页路由：
```php
Route::get('/', function () {
    return view('welcome');
});
```
这段代码的意思是：当访问应用首页http://laravel.inner.com的时候，返回/resources/views/welcome.blade.php视图中的内容并渲染到浏览
器页面中
> 1.2 GET请求路由定义
```php
自定义一个/hello请求
Route::get('/hello', function () {
    return "HELLO WORLD!";
});
```
在浏览器输入:http://laravel.inner.com/hello,报错: 404
```php
解决办法:
nginx location里面加上　try_files $uri $uri/ /index.php?$query_string;

 location /{
             try_files $uri $uri/ /index.php?$query_string;
            }
```
