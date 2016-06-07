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
* Certain classes from swan: `import interdroid.swan.ExpressionManager -> import interdroid.swancore.swanmain.ExpressionManager`