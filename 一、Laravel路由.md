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
    return "Laravel GET!";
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
> 1.3 POST请求路由定义
```php
Route::get('/testPost',function(){
    $csrf_token = csrf_token();
    $form = <<<FORM
        <form action="/hello" method="POST">
            <input type="hidden" name="_token" value="{$csrf_token}">
            <input type="submit" value="Test"/>
        </form>
FORM;
    return $form;
});

Route::post('/hello',function(){
    return "Laravel POST!";
});

首先我们定义一个/testPost页面用于提交POST请求表单，在http://laravel.inner.com/testPost页面点击“Test”按钮，
页面跳转到http://laravel.inner.com/hello
```
laravel框架中只要是涉及到post传值都需要传 _token ,这是框架中为了防止crsf攻击所做的安全措施
> 1.4 其它便捷路由定义<br>使用Route门面上的match方法匹配多种请求方式
```php
Route::match(['get','post'],'/hello',function(){
   return "Hello Laravel!";
});
```
当然还使用更方便的any方法匹配所有请求方式：
```php
Route::any('/hello',function(){
    return "Hello Laravel!";
});
```
