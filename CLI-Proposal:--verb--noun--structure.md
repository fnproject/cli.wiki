This proposal suggests changing the Fn CLI from a [noun][verb] structure to a [verb][noun] structure. Resulting in a more intuitive, human-readable approach that would bring a consistent feel to the CLI. It is a common pattern among other CLI's that developers may be using alongside Fn. A more detailed analysis of the Fn CLI and other CLI's can be found: [CLI Analysis](https://github.com/fnproject/cli/wiki/CLI-Analysis).

The [Verb Noun matrix](https://github.com/fnproject/cli/wiki/CLI-Analysis#verb-to-noun-matrix) shows how many of the nouns that are self-contained and unrelated to a verb. Therefore these should be their own high-level commands along with all other verbs:

|self-contained nouns|verbs|
|:---:|:---:|
|start|create|
|update|delete| 
|build-server|list|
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
|calls / call|


_note:_ 
There is confusion about the use of apps/routes vs app/route (singular use of `app/route/call/image`). Looking back at [Singular vs Plural](https://github.com/fnproject/cli/wiki/CLI-Analysis#singular-vs-plural-vs-both) the use of both plural and singular nouns are both valid:
```
~ $ fn create app/apps <app>
~ $ fn delete route/routes <app> </route>
```
When using 'fn get' and 'fn list', get is used to return a single object, specificly a function call, and list is used to return multiple apps/routes/calls etc. 
```
~ $ fn list apps
java-app
string-reverse-app

~ $ fn list routes java-app
/hello-java-function  <dockerhub_username>/hello2:0.0.2	   localhost:8080/r/java-app/hello-java-function
/test-route           <dockerhub_username>/hello2:0.0.2	   localhost:8080/r/java-app/test-route

~ $ fn list calls <app>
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

All subcommands of 'fn images' exist as top-level commands, this makes the use of images redundant and should be removed:
```
~ $ fn images build/bump/call/deploy/push/run/test ...
~ $ fn build/bump/call/deploy/push/run/test ...
```

## Logical Grouping of Commands
Its common practice for other CLI's to logically group commands together within the help text, this makes it easier for developers to scan through a more structure help text.

|**Management**|**Development**|**Server**|**Other**|
| :---: | :---: | :---: | :---: |
|create|run|start|help|
|delete|test|build-server|version|
|update|call|||
|list|init|||
|get|deploy|||
|set|bump|||
|unset|push|||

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
     create, c     create a new app/route
     list, l       list all app's/route's/calls
     update, u     update an app/route
     delete, d     delete an app/route
     get           get function call info per app
     set           set specific features ?
     unset         Unset specific features ?
     aws-import    converts an existing Lambda function to an image, where the function code is downloaded to a 
                   directory in the current working directory that has the same name as the Lambda function.

DEVELOPMENT COMMANDS:
     init          create a local func.yaml file
     call          call a remote function
     deploy        deploys a function to the functions server. (bumps, build, pushes and updates route)
     build         build function version
     bump          bump function version
     push          push function to Docker Hub
     run           run a function locally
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

## Details of commands and usages

#### create, c
```
COMMANDS:
     app     create a new app
     route   create a new route

EXAMPLE:
     fn create app <app>
     fn create route <app> </path> 
```

#### delete, d
```
COMMANDS:
     app     delete an app
     route   delete a route

EXAMPLE:
     fn delete app <app>
     fn delete route <app> </path> 
```

#### update, u
```
COMMANDS:
     app      create an app
     route    update a route
     server   update server (pulls latest version)
     cli      update cli (pulls latest version)

EXAMPLE:
     fn update app <app>
     fn update route <app> </path> 
     fn update server
     fn update cli
```

#### get 
```
COMMANDS:
     app       get a specified app
     route     get a specified route
     config    get configuration for apps and routes
     call      get a specified call
     logs      get logs for a call

EXAMPLE:
     fn get app <app>
     fn get route <app> </path> 
     fn get config app <app> <key>
     fn get call <app> <call-id>
     fn get logs <app> <call-id>
```

#### set
```
COMMANDS:
     config   set configuration for apps and routes 

EXAMPLE:
     fn set config app <app> <key> <value>
     fn set config route <app> </path> <key> <value>
```

#### unset
```
COMMANDS:
     config   unset configuration for apps and routes 

EXAMPLE:
     fn unset config app <app> <key> 
     fn unset config route <app> </path> <key> 
```

#### list, l
```
COMMANDS:
     apps     display all apps 
     routes   display all routes for specific
     calls    display all calls 
     config   display all configs for apps and routes

OPTIONAL:
     <app>:     to specify an app
     </path>:   to specify a route
     
EXAMPLE:
     fn list apps
     fn list routes          (all routes)
     fn list routes <app>    (specific to an app)
     fn list calls           (all calls)
     fn list calls <app>     (specific to an app)
     fn list config <app>
     fn list config </path>
```
 
#### run
```
EXAMPLE:
     fn run 
```

#### test
```
EXAMPLE:
     fn test 
```

#### call
```
EXAMPLE:
     fn call <app> </path> 
```

#### init
```
EXAMPLE:
     fn init --runtime java/go/python/etc <function_name> 
```

#### deploy
```
EXAMPLE:
     fn deploy --app <app>  
```

#### bump
```
EXAMPLE:
     fn bump 
```

#### push
```
EXAMPLE:
     fn push --registry <dockerhub_username> 
```

#### start
```
COMMANDS:
     server    starts a functions server

EXAMPLE:
     fn start server
```

#### build-server
```
EXAMPLE:
     fn build-server
```

#### version
```
EXAMPLE: 
     fn version
```

#### help, h
```
EXAMPLE:
     fn help
     fn help create
     fn help apps
```

## Examples:
#### Developer user experience (initial):
```
~ $ fn init --runtime java <app>
~ $ fn run
~ $ fn create route <app> </path> --image <image>
~ $ fn list routes <app> 
~ $ fn deploy --app <app>
~ $ fn call <app> </path>
~ $ fn list calls <app>
~ $ fn get calls <app> <call-id>
```

#### Trouble Shooting:
```
~ $ fn get logs <app> <call-id>
~ $ fn inspect app <app>
~ $ fn inspect route <app> </path>
~ $ fn list calls <app>
~ $ fn get calls <app> <call-id>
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
_This option is open for discussion as the approach proposec to take with 'list' is to use the plural of the object to replace the list command:_
```
~ $ fn apps config <app>                   ||         fn list apps config(s?) <app>
~ $ fn routes config <app> </path>         ||         fn list routes config(s?) <app> </path>
```

