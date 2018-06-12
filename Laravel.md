## laravel安装(5.2为例)
> 下载laravel
```php
  1. sudo git clone https://github.com/laravel/laravel.git

  2. cd laravel  && git checkout   5.2
```
> 安装composer
```php
  1. curl -sS https://getcomposer.org/installer | php

  2. 将下载下来的composer.phar复制为composer： cp composer.phar /usr/local/bin/composer
   
  3. 在laravel目录下执行:composer  install
     
```
_install时可能报错:_
```php
Failed to decode response: zlib_decode(): data error
```
解决办法:
```php
运行composer diagnose,发现下列报错:
...
Checking pubkeys: FAIL
Missing pubkey for tags verification
Missing pubkey for dev verification
Run composer self-update --update-keys to set them up
```
警告比较清楚的说明是通过 http 不安全协议,解决办法如下:
```php
composer config -g repo.packagist composer http://packagist.phpcomposer.com
composer config -g secure-http false
```
设置一下composer的cache目录(默认在home目录下)
```php
修改当前目录下的composer.json文件,找到config段,新增 "cache-dir": "/disk1/install/laravel/cache/"

"config": {
        "preferred-install": "dist",
        "cache-dir": "/disk1/install/laravel/cache/"
    }

```
> 执行 composer  install 
> 配置生成并配置密钥
```php
laravel]$ cp .env.example   .env
laravel]$ php artisan key:generate
可以看到生成的密钥写到了.env文件中
然后将密钥配置到config/app.php中：
'key' => env('APP_KEY','ecnEEgmtd0D9aCuINjG8XNrxS6BXZ0I15Rd9n13fG4w='),
```
> 访问访问:http://laravel.inner.com/ 一切OK