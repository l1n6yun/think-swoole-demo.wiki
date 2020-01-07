## 创建 Event listener
```bash
php think make:listener WebsocketTest
```

WebsocketTest.php

```php
<?php
declare (strict_types=1);

namespace app\listener;

use think\Container;
use think\swoole\Websocket;

class WebsocketTest
{
    private $websocket;

    /**
     * WebsocketTest constructor.
     * @param Container $container
     */
    public function __construct(Container $container)
    {
        $this->websocket = $container->make(Websocket::class);
    }
    
    /**
     * 事件监听处理
     * @param $event
     */
    public function handle($event)
    {
        $this->websocket->emit("test", ['msg' => $event['msg']]);
    }

}
```

## 配置

```php
'websocket'  => [
    'enable'        => false,
    'handler'       => Handler::class,
    'parser'        => Parser::class,
    'ping_interval' => 25000,
    'ping_timeout'  => 60000,
    'room'          => [
        'type'  => 'table',
        'table' => [
            'room_rows'   => 4096,
            'room_size'   => 2048,
            'client_rows' => 8192,
            'client_size' => 2048,
        ],
        'redis' => [

        ],
    ],
    'listen'        => [
        'test' => \app\listener\WebsocketTest::class,
    ],
    'subscribe'     => [],
],
```

## 前端

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta content="width=device-width, initial-scale=1, shrink-to-fit=no" name="viewport">
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" rel="stylesheet">
    <title>WebSocket Test!</title>
</head>
<body>

<div class="container bs-docs-container">
    <h1>WebSocket Test!</h1>
    <div class="form-group">
        <label for="log">Log</label>
        <textarea autocomplete="off" class="form-control" disabled id="log" rows="20"></textarea>
    </div>
    <button class="btn btn-primary" onclick='socket.emit("chatMessage",{"msg":"你好！"})' type="button">发送消息</button>
    <button class="btn btn-success" onclick='socket.emit("join",{"room":"room1"})' type="button">加入房间</button>
    <button class="btn btn-danger" onclick='socket.emit("leave",{"room":"room1"})' type="button">退出房间</button>
</div>

<script src="https://code.jquery.com/jquery-3.4.1.slim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.15.0/umd/popper.min.js"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"></script>
<script src="https://cdn.bootcss.com/socket.io/2.3.0/socket.io.js"></script>

<script>
    const socket = io('http://127.0.0.1:81');
    socket.on("connect", function (res) {
        $('#log').val($('#log').val() + "» 链接成功\n")
    });
    socket.on("chatMessage", function (res) {
        $('#log').val($('#log').val() + "» " + JSON.stringify(res) + "\n")
    });
</script>
</body>
</html>
```