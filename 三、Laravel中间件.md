## Laravel中间件

> 中间件作用
```php
中间件提供一个方便的机制来过滤进入应用程序的HTTP请求.也可以被用来执行各式各样的任务
所有的中间件都位于 app/Http/Middleware 目录内
```

> 建立中间件
要建立一个新的中间件，可以使用 ```php artisan make:middleware``` 这个 Artisan 命令：
自定义中间件类只需要定义一个handle方法即可，然后我们将主要业务逻辑定义在该方法中
```php
php artisan make:middleware TestMiddleware //生成一个名为TestMiddleware.php的中间件文件
```

> Before/After 中间件

如果我们想在请求处理前执行业务逻辑(常用)，则在$next闭包执行前执行业务逻辑操作：
```php
<?php

namespace App\Http\Middleware;

use Closure;

class BeforeMiddleware
{
    public function handle($request, Closure $next)
    {
        // 执行业务逻辑操作 
         if($request->input('age')<18){
           return redirect()->route('refuse');
          }
        return $next($request);
    }
}
```

如果想要在请求处理后执行中间件业务逻辑，则在$next闭包执行后执行操作：
```php
<?php

namespace App\Http\Middleware;

use Closure;

class AfterMiddleware
{
    public function handle($request, Closure $next)
    {
        $response = $next($request);

        // 执行动作

        return $response;
    }
}
```
> 注册中间件

建立中间件后，需要在app/Http/Kernal.php中注册，这里就涉及到该中间件的作用范围

* 全局中间件(感觉用得不多)

若希望中间件被所有的HTTP请求给执行，只要将中间件的类加入到app/Http/Kernel.php的$middleware 属性清单列表中
```php
protected $middleware = [
        \Illuminate\Foundation\Http\Middleware\CheckForMaintenanceMode::class,
        'test' => \App\Http\Middleware\TestMiddleware::class,  //注册全局中间件 对所有http请求生效
    ];
```

* 局部中间件

给指定路由执行的中间件,新增TestMiddleware到Kernel的$routeMiddleware属性：
```php
protected $routeMiddleware = [
    'auth' => \App\Http\Middleware\Authenticate::class,
    'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
    'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
    'test' => \App\Http\Middleware\TestMiddleware::class,  //局部中间件,对应用该中间件的路由生效
];

```

* 定义路由

在routes.php中定义路由如下： 
```php
Route::group(['middleware'=>'test'],function(){
    Route::get('/write/laravelacademy',function(){
        //使用Test中间件
    });
    Route::get('/update/laravelacademy',function(){
       //使用Test中间件
    });
});

Route::get('/age/refuse',['as'=>'refuse',function(){
    return "未成年人禁止入内！";
}]);
```

在浏览器访问http://laravel.inner.com/write/laravelacademy?age=15时就会跳
转到http://laravel.inner.com/age/refuse