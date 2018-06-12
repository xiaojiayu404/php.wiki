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
Failed to decode response: zlib_decode(): data error```
解决办法:
```php
运行composer diagnose

```