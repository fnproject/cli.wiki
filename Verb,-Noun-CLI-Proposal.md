Relating back to our [CLI Analysis](https://github.com/fnproject/cli/wiki/CLI-Analysis), it makes sense to write up a detailed proposal of what a <verb> <noun> CLI would look like. The Fn CLI is currently structured <noun> <verb> however, we believe a more intuitive approach would be <verb> <noun>.

If we refer back to the noun, verb matrix there are many nouns that are self contained and unrelated to a verb. Therefore theses should be their own high level comamnds:
* start
* update
* build-server
* init
* deploy
* logs
* test
* call
* build
* help

`fn update` currently pulls the latest version of the server, it would be a nice addition if updated the CLI also, or could specify what to update such as: `fn update server / cli`.

With the build-server command this is inconsistent with the rest of the cli so should be split up, similar to that of above. 'fn build server'.

All subcommands of 'fn images' exist as top-level commands, this makes the use of images redundant and removable?
```
fn images build/bump/cll/deploy/push/run/test ...
fn build/bump/cll/deploy/push/run/test ...
```
Both commands do the same things, with the same help text so this is just duplicate code/help text which can be removed.


### Help Text
As we've seen in other CLI's, logically grouping commands together within the help text is a common practice and makes it easier for developers.
|Server|Management|ToubleShooting|Other|
| :---: | :---: | :---: | :---: | :---: |
|start|create|logs|help|
|update|delete|inpsect|version|
|build-server|update|test||
|call||||
|||||
|||||
|||||

   * call
   * config
   * push
   * build
   * run
   * bump
   * deploy
   * init
 
* Troubleshooting
   * logs
   * inspect
   * test

* Other Commands
   * help
   * version 


The user having to specify the app name on most commands is repetitive and tedious, an additional thought would be to propose a more directory structure the boilerplates would generate to include an app.yaml. The name of the app could then be specified within the 'app.yaml' and the need to manually type in the app_name each time is resolved. This is similar to what git use when looking for `.git` files within source code. This would make for an easier developer experience.
