The AutoMove extension can be used to automatically move a torrent when it has finished downloading. It features a powerful parameter matching engine that can be used to extract data from a torrents *Label* or *Name* and use in the target path.

## Adding a simple rule
* Click *Settings - AutoMove*.
* Click the blue *Add rule* button.
* Enter a name for the rule, eg *Move "Movies" to archive*.
* Select *Label* in the parameter drop down and enter `^Movies$` as the pattern.
* Enter a target path.
* Click *Save rule*.

This rule will match any torrent that has a label of *Movies* and move the completed files to the path you specify.

## Advanced rule
* Click *Settings - AutoMove*.
* Click the blue *Add rule* button.
* Enter a name for the rule, eg *Move "TV Shows" to the TV archive*.
* Select *Label* in the parameter drop down and enter `^TV Shows/(?<name>.*)$` as the pattern.
* Click the blue button with a plus sign to add another parameter.
* Select *Name* for the source of the new parameter and enter `(?<season>S[\d]+)E[\d]+` as the pattern.
* For the target path, enter `E:\TV\${name}\${season}`.

This rule will match any torrent that has a label of *TV Shows/Show Name* and where the name contains `S01E10` (or any other combination of season/episode values), and move it to `E:\TV\Show Name\S01`.