The `IMigrator` is a database migration component responsible for running any embedded SQL resources against the [[Data/IDbConnection|IDbConnection]]. It runs all embedded resources with a `.sql` extension on Hadouken startup.

## Methods

### `void Migrate()`
Runs all migrations in the assemblies for the current AppDomain.