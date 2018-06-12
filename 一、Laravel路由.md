## Laravel路由
> 查看当前所有路由
```php
laravel]$ php artisan route:list
```

> 1.1 默认示例

Laravel中所有路由定义在/app/Http/routes.php文件中，该文件默认定义了应用的首页路由：
```php
Route::get('/', function () {
    return view('welcome');
});
```
这段代码的意思是：当访问应用首页http://laravel.inner.com的时候，返回/resources/views/welcome.blade.php
视图中的内容并渲染到浏览器页面中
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

首先我们定义一个/testPost页面用于提交POST请求表单，在http://laravel.inner.com/testPost页面点击
“Test”按钮，页面跳转到http://laravel.inner.com/hello
```
laravel框架中只要是涉及到post传值都需要传 _token ,这是框架中为了防止crsf攻击所做的安全措施
但是有个问题，如果我写api，采用post方式，怎么办呢？际上很简单,官方提供了接口可以用来设置
```php
laravel的csrf防范是通过app/http/Middleware目录下的中间件VerifyCsrfToken.php来生效的，如下所示
在官方的代码有个属性$except，可以专门用来设置哪些路由不用做csrf验证

vim app/Http/Middleware/VerifyCsrfToken.php
###/hello接口不使用crsf检验
protected $except = [
            '/hello',
    ];

```
> 1.4 其它便捷路由定义

使用Route门面上的match方法匹配多种请求方式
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
> 2.1 必选参数

必选参数
```php
注意:外闭包函数中的参数与路由参数一一对应

Route::get('/hello/{name}/by/{user}',function($name,$user){
    return "Hello {$name} by {$user}!";
});
```
这样在浏览器中访问http://laravel.inner.com/hello/Laravel/by/Laravel则会输出：
```php
Hello Laravel by Laravel!
```
> 2.2 可选参数

有时候我们并不总是想要输入对应参数，也就是说，我们期望参数是可有可无的，可以设置参数默认值
```php
Route::get('/hello/{name?}',function($name="Laravel"){
    return "Hello {$name}!";
});
```
> 2.3正则约束

有时候我们希望对路由有更加灵活的条件约束，可以通过正则表达式来实现
```
Route::get('/hello/{name?}',function($name="Laravel"){
    return "Hello {$name}!";
})->where('name','[A-Za-z]+');
```
该条件约束意味着$name参数只能包含大小写字母，如果包含数字或中文就会抛出NotFoundHttpException异常
如果我们想要在全局范围内对参数进行条件约束，可以在RouteServiceProvider的boot方法中做如下定义
```php
public function boot(Router $router)
{
    $router->pattern('name','[A-Za-z]+');
    parent::boot($router);
}
```
服务提供者的boot方法在所有服务提供者的register方法执行完毕后开始执行，也就是说，我们可以在boot方法对任意
服务容器中的对象进行依赖注入。