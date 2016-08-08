```php

// Creating the manager
$broadcastManager = new EdwinLuijten\Ekko\BroadcastManager();

// Setting a default broadcaster
$broadcaster = new EdwinLuijten\Ekko\Broadcasters\RedisBroadcaster(new Predis\Client());
$broadcastManager->setDefaultBroadcaster($broadcaster);

// Broadcast a message using the default broadcaster
$broadcastManager->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);

// Adding other broadcasters
$pusherBroadcaster = new EdwinLuijten\Ekko\Broadcasters\PusherBroadcaster(new Pusher('app_key', 'app_secret', 'app_id'));
$broadcastManager->add('pusher', $pusherBroadcaster);

// Calling a broadcaster
$broadcastManager->connection('pusher')->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
```
