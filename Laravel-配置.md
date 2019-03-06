Pea 底层使用 Redis，共享 Laravel 的数据库配置。
使用之前需要在`config/database.php`的 `redis` 配置项中添加 `pea` 一项，如下：

```
'redis' => [

    'cluster' => false,

    'default' => [
	'host'     => '127.0.0.1',
	'port'     => 6379,
	'database' => 0,
    ],

    'pea' => [
	'host'     => '127.0.0.1',
	'port'     => 6379,
	'database' => 2,
    ],

]

```

如果没有指定 `pea` 专用配置，则自动选用默认配置。