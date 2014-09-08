The `IDbConnection` is a low-level component responsible for executing SQL queries against a data source. In Hadouken, that data source is a SQLite database. It is most commonly used in repository implementations needing something more than the [[Data/IKeyValueStore|IKeyValueStore]].

## Methods

### `int Execute(string commandText, object parameter = null)`
Executes the given command text (SQL query) using the `parameter` object as data for any specified parameters in the query. Returns the number of rows affected.

### `IEnumerable<T> Query<T>(string commandText, object parameter = null)`
Executes the given command text (SQL query) using the `parameter` object as data for any specified parameters in the query. Maps the resulting rows to the type passed as the generic parameter `T`. Returns a list of mapped type instances.