The `IMessageBus` is an in-memory message bus that can be used to publish or subscribe to messages. For example, to listen for a torrent being added, simply do `messageBus.Subscribe<TorrentAddedMessage>(msg => DoSomething(msg.Torrent));`.

## Methods

### `void Publish<T>(T message) where T : class, IMessage`
Publishes the specified message to any callbacks or handlers listening.

### `void Subscribe<T>(Action<T> callback) where T : IMessage`
Subscribes the specified `callback` to any messages of type `T`.

### `void Unsubscribe<T>(Action<T> callback) where T : IMessage`
Unsubsribes the specified `callback` to messages of type `T`.