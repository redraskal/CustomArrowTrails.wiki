All available command aliases:
* /customarrowtrails
* /customarrowtrail
* /arrowtrail
* /atrail

Arguments labeled with <> are required while [] is an optional argument.

| Command                             | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| /arrowtrail [username] \<particle/disable\> | Toggles the arrow trail particle for you, or another player. |
| /arrowtrail list                    | Displays a list of the available particles to use.           |
| /arrowtrail reload                  | Reloads the data files.                                      |

 
___

| Permission                 | Description                                                                   | Default  |
| -------------------------- | ----------------------------------------------------------------------------- | :-------:|
| arrowtrail.*               | Wildcards are supported in this plugin.                                       | ❌       |
| arrowtrail.effect.*        | Having this permission allows the player to enable all the available effects. | ❌       |   
| arrowtrail.effect.<effect> | Having this permission allows the player to enable the specified effect.      | ❌       |
| arrowtrail.force           | Having this permission allows the user to forcefully enable/disable effects.  | ❌       |
| arrowtrail.disable         | Having this permission allows the player to disable their effect.             | ✔️       |
| arrowtrail.list            | Having this permission allows the user to get a list of available effects.    | ✔️       |
| arrowtrail.reload          | Having this permission allows the user to reload the data file.               | ❌       |
