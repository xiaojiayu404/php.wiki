## Laravel路由命名
> 基本使用
 路由命名可以让我们在使用route函数生成指向该路由的URL或者生成跳转到该路由的重定向变得更加方便
```php
使用as关键字来为路由命名：

Route::get('/hello/laravel',['as'=>'academy',function(){
    return 'Hello Laravel！';
}]);

Route::get('/testNamedRoute',function(){
   return route('academy');
});
```
当我们访问:http://laravel.inner.com/testNamedRoute时,页面输出：http://laravel.inner.com/hello/laravel
我们修改上述闭包内代码：
```php
Route::get('/testNamedRoute',function(){
   return redirect()->route('academy');
});
```
当访问:http://laravel.inner.com/testNamedRoute时,页面跳转到:http://laravel.inner.com/hello/laravel
我们甚至还可以在使用带参数的路由命名：
```php
Route::get('/hello/laravel/{id}',['as'=>'academy',function($id){
    return 'Hello Laravel '.$id.'！';
}]);

测试路由定义如下：

Route::get('/testNamedRoute',function(){
    return redirect()->route('academy',['id'=>1]);
});
```
浏览器中访问http://laravel.inner.com/testNamedRoute时会跳转到http://laravel.inner.com/hello/laravel/1



