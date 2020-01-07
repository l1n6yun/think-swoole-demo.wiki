## 创建文件

在app目录下新建如下目录结构

```
www
├─app
│  ├─controller
│  ├─rpc
│  │  ├─interfaces
│  │  │  ├─DemoInterface.php
│  │  │
│  │  ├─services
│  │  │  ├─DemoService.php
```

DemoInterface.php

```php
namespace app\rpc\interfaces;


interface DemoInterface
{
    public function sqrt($int);
}
```

DemoService.php

```php
namespace app\rpc\services;


use app\rpc\interfaces\DemoInterface;

class DemoService implements DemoInterface
{
    public function sqrt($int)
    {
        return sqrt($int);
    }
}
```

## 服务端配置

```php
'rpc'        => [
    'server' => [
        'enable'   => true,
        'port'     => 9000,
        'services' => [
            'DemoService' => \app\rpc\services\DemoService::class,
        ],
    ],
    'client' => [],
],
```

## 客户端配置

```php
'rpc'        => [
    'server' => [
        'enable'   => false,
        'port'     => 9000,
        'services' => [],
    ],
    'client' => [
        'Test'=>[
            'host'=>'127.0.0.1',
            'port'=>9000
        ]
    ],
],
```

在客户端执行

```bash
php think rpc:interface
```

执行成功之后 `app` 目录下会生成一个 `rpc.php` 文件，可以看到服务端创建的接口。

```php
/**
 * This file is auto-generated.
 */

declare(strict_types=1);

namespace rpc\contract\Test;

interface DemoInterface
{
	const RPC = 'Test';

	public function sqrt($int);
}

```

## 客户端调用RPC

```php
namespace app\controller;

use app\BaseController;
use rpc\contract\Test\DemoInterface;

class Index extends BaseController
{
    public function testRpc(DemoInterface $demo)
    {
        return $demo->sqrt(1048576);
    }
}
```

访问链接 http://127.0.0.1/index/testRpc 查看效果