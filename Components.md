# What is a component?
A component in Hadouken is anything that can be used as a dependency. For example, Hadouken has a `IMessageBus` which classes can depend upon.

## Built-in (common) components
* [[BitTorrent/ITorrentEngine|ITorrentEngine]]
* [[Data/IDbConnection|IDbConnection]]
* [[Data/IKeyValueStore|IKeyValueStore]]
* [[Data/IMigrator|IMigrator]]
* [[IO/IFileSystem|IFileSystem]]
* [[IO/IGlobber|IGlobber]]
* [[Logging/ILogger|ILogger]]
* [[Messaging/IMessageBus|IMessageBus]]
* [[Net/IHttpClient|IHttpClient]]
* [[Net/ISmtpClient|ISmtpClient]]
* [[Text/IJsonSerializer|IJsonSerializer]]
* [[Timers/ITimerFactory|ITimerFactory]]