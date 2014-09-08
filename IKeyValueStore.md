The `IKeyValueStore` is a simple key/value-store that uses an SQLite database as storage. It serializes any values to JSON before saving, and de-serializes upon loading. It should be used for simple things, like config values and other settings.

## Methods

### `T Get<T>(string key, T defaultValue = default(T))`
Tries to load the value specified by `key`, optionally returning `defaultValue` if it was not found.

### `IDictionary<string, object> GetMany(string section)`
Returns a dictionary of key/values where each key starts with `section`, eg. `GetMany("bt.")` will return all values with a key starting with `bt.`.

### `void Set(string key, object value)`
Associates the given `key` with the `value`. Overwrites existing keys/values.

### `void SetMany(IDictionary<string, object> items)`
Associates each entry's key in the dictionary with its value. Overwrites exitisting keys/values.