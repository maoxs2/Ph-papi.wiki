Config - 配置
===

Config就在core文件夹下config文件夹中，不同文件名对应不同模块的配置。

> Ph-papi的思想和别的框架不同，我们鼓励大家修改core中的所有东西，当然因为可能你不太有时间所以我们才设计了Config来方便各位……
>
> 总而言之，千万不要因为修改core（核心）文件夹中的内容而感到害怕！

#### ~~admin.php~~

~~自带管理模块配置~~

> ADMIN_URL 进入管理模块的Url地址(全局最高优先级)
>
> ADMIN_NAME 用户名
>
> ADMIN_PASSWD 密码

#### database.php 

默认数据库配置

默认是这样的：

```php 
return array(
    'database_type' => 'mysql',
    'database_name' => 'test',
    'server' => 'localhost',
    'username' => 'root',
    'password' => '',
    'charset' => 'utf8'
);
```

其中：

> database_type 数据库类型，PDO支持啥它就支持啥……
> 
> database_name 数据库名，**请先手动创建此数据库**
> 
> server 数据库服务器地址，本地就是localhost，如果是外部服务器就输ip地址
>
> username 用户名，不建议root
>
> password 用户名对应密码
> 
> charset 字符编码，建议就utf8

#### ~~module.php~~

~~外置模块配置~~

#### route.php 

路由配置

```php 
return array(
    'CTRL' => 'index',
    'ACTION' => 'index',
);
```

> CTRL 默认Controller（控制器）名
>
> ACTION 默认方法名
>
> 简而言之就是用户不敲控制器和方法的时候找到谁的问题……
