## Intro
Starting from 7 June 2016, the swanLakeActivity code was split into:
* swanCore - the main library which provides functionality for both swanLakeActivity and Swan Wear
* swansong - swan song implementation, also available on jcenter()
* swaninterface - program interface to swan sensors, also available in sensors
* swanLakeActivity - sensor implementation, proximity and beacon functionality
* wear - swan for android wear, wear sensor implementation


## Migration

### Import rename
After the code was split in multiple libraries, some import names changed:
* For swansong imports:`import interdroid.swan.swansong.* -> interdroid.swancore.swansong`
* Classes from swan interface: `import interdroid.swan.ExpressionManager -> import interdroid.swancore.swanmain.ExpressionManager`

### Using jcenter() instead of jars in your applications
Before, we had to manually add the following jar in your application's build.gradle:  
`compile files('libs/antlr-3.4-complete-no-antlrv2.jar')`  
` compile files('libs/swan-song.jar')`  
`compile files('libs/swan.jar')`  

this is no longer the case, we uploaded the jars on jcenter(). Use this instead:  
`compile 'interdroid.swancore.swanmain:swaninterface:1.0.0'`

If you want to have the newest version of swan interface you can also add something like this:
`compile 'interdroid.swancore.swanmain:swaninterface:1.+`

The statement will take the newest version of swaninterface with major version 1

## Example
A working example is SwanMonitor. Please check last commits for changes.