# CLI Proposal of a [verb] [noun] structure

The Fn CLI is currently structured [noun] [verb] however, we believe a more intuitive approach would be [verb] [noun]. It makes sense to write up a detailed proposal of what a <verb> <noun> CLI would look like in relation to our [CLI Analysis](https://github.com/fnproject/cli/wiki/CLI-Analysis).


If we start by looking at the [Verb Noun matrix](https://github.com/fnproject/cli/wiki/CLI-Analysis#verb-to-noun-matrix) there are many nouns that are self-contained and unrelated to a verb. Therefore these should be their own high-level commands along with all other verbs:

|self-contained nouns|verbs|
|:---:|:---:|
|start|create|
|update|delete| 
|build-server|list ?|
|init|update|
|deploy|bump|
|test|inspect|
|help|set|
|run|get|
|call|unset|
|build|aws-import|

With the second-level commands referring to the groups:

|second-level nouns|
|:---:|
|apps / app|
|routes / route|
|images?? / image??|
|calls / call|


_note:_ 
There is confusion about the use of apps/routes vs app/route, singular use of `app/route/call/image`. If we look back at  [Singular vs Plural](https://github.com/fnproject/cli/wiki/CLI-Analysis#singular-vs-plural-vs-both) we can propose the use of singular when using one of the top-level commands:
```
~ $ fn create app <app>
~ $ fn delete route <app> </route>
```
The plural use of `apps/routes/images/calls` should be used when you expect actions to take place on 1 to many objects. By removing the command `list` and replacing with the plural second-level commands to produce a list:
```
~ $ fn apps
java-app
string-reverse-app

~ $ fn routes java-app
/hello-java-function  <dockerhub_username>/hello2:0.0.2	   localhost:8080/r/java-app/hello-java-function
/test-route           <dockerhub_username>/hello2:0.0.2	   localhost:8080/r/java-app/test-route

~ $ fn calls <app>
ID: 01C9RQPM7G47WG200000000000
App: java-app
Route: /hello-java-function
Created At: 2018-03-29T11:18:49.840Z
Started At: 2018-03-29T11:18:50.366Z
Completed At: 2018-03-29T11:18:50.367Z
Status: success

ID: 01C9RG0N7147WGA00000000000
App: java-app
Route: /test-route  
Created At: 2018-03-29T09:04:29.921Z
Started At: 2018-03-29T09:04:30.432Z
Completed At: 2018-03-29T09:04:30.441Z
Status: success
```

When listing calls you can currently use `fn calls get <app> <call-id>` to get a specific call. As this only returns one call it makes sense to follow the same structure mentioned previously and use `get` as the top-level command and 'call` as the second-level command:
```
~ $ fn get call <app> <call-id>
```

All subcommands of 'fn images' exist as top-level commands, this makes the use of images redundant and should be removed:
```
~ $ fn images build/bump/cll/deploy/push/run/test ...
~ $ fn build/bump/cll/deploy/push/run/test ...
```

## Logical Grouping of Commands
As we've seen in other CLI's, logically grouping commands together within the help text is a common practice and makes it easier for developers.

|**Management**|**Server**|**ToubleShooting**|**Other**|
| :---: | :---: | :---: | :---: |
|create|start|logs|help|
|delete|update|inpsect|version|
|update|build-server|test||
|call||||
|push||||
|run||||
|bump||||
|deploy||||
|init||||
|get||||
|set||||
|unset||||

## Help Text:
The result of 'fn help' would be as follows:
```
Fn command line tool

ENVIRONMENT VARIABLES:
   FN_API_URL - Fn server address
   FN_REGISTRY - Docker registry to push images to, use username only to push to Docker Hub - [[registry.hub.docker.com/]USERNAME]

SERVER COMMANDS:
     start         start a functions server
     update        pulls latest functions server
     build-server  builds custom fn server

MANAGEMENT COMMANDS:
     init          create a local func.yaml file
     create, c     create a new app/route
     update, u     update an app/route
     config        manage your apps's/route's function configs
     delete, d     delete an app/route
     call          call a remote function
     deploy        deploys a function to the functions server. (bumps, build, pushes and updates route)
     build         build function version
     bump          bump function version
     push          push function to Docker Hub
     get           get function call info per app
     set           set specific features ?
     unset         Unset specific features ?
     aws-import    converts an existing Lambda function to an image, where the function code is downloaded to a 
                   directory in the current working directory that has the same name as the Lambda function.

TROUBLESHOOTING COMMANDS:
     inspect, i    retrieve one or all apps/routes properties
     logs          get logs for a call. Must provide call_id or last to retrieve the most recent calls logs.
     test          run functions test if present

OTHER COMMANDS:
     version       displays server and cli versions
     help          shows a list of commands or help for one command

GLOBAL OPTIONS:
   --verbose --verbose, -v --verbose  Use --verbose to enable verbose mode for debugging
   --help, -h                         show help
   --version                          print only the version

LEARN MORE:
   https://github.com/fnproject/fn
```

## Examples:
#### Developer user experience (initial):
```
~ $ fn init --runtime java <app>
~ $ fn run
~ $ fn create route <app> </path> --image <image>
~ $ fn routes <app> 
~ $ fn deploy --app <app>
~ $ fn call <app> </path>
~ $ fn calls <app>
~ $ fn get call <app> <call-id>
```

#### Trouble Shooting:
```
~ $ fn logs <app> <call-id>
~ $ fn inspect app <app>
~ $ fn inspect route <app> </path>
~ $ fn calls <app>
~ $ fn get call <app> <call-id>
```

#### Configuration Management Process
```
~ $ fn set (app?) config <app> <key> <value>
~ $ fn set (route?) config <app> </path> <key> <value>

~ $ fn get (app?) config <app> </path> <key>
~ $ fn get (route?) config <app> </path> <key>

~ $ fn unset (app?) config <app> <key>
~ $ fn unset (route?) config <app> </path> <key>
```
_This option is open for discussion as the approach we propose to take wit 'list' is to use the plural of the object to replace the list command:_
```
~ $ fn apps config <app>                   ||         fn list app config(s?) <app>
~ $ fn routes config <app> </path>         ||         fn list route config(s?) <app> </path>
```

## Additional Thoughts:

With the build-server command, there is an inconsistency with the rest of the CLI due to following a <verb-noun> structure which isn't adopted elsewhere. This should be split to conform with the proposed structure, <verb> <noun>. This also increases the desire of having 'server' as a second-level command, similar to apps/routes etc. Therefore the following commands for the server would be:
```
~ $ fn start server
~ $ fn build server
~ $ fn update server
```
As `fn update` currently pulls the latest version of the server, it would be a nice addition to update the CLI also 'fn update cli'.

Currently, the user has to specify the app name on most commands is repetitive and tedious, an additional thought would be to propose a more directory structure the boilerplates would generate to include an app.yaml. The name of the app could then be specified within the 'app.yaml' and the need to manually type in the app_name each time is resolved. This is similar to what git use when looking for `.git` files within the source code. This would make for an easier developer experience.

