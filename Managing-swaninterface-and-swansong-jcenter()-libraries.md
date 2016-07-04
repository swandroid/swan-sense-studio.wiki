## Introduction
`swaninterface` and `swansong` libraries are used by applications which want to access SWAN. They are included in the github, but also present in the jcenter() android repository for easy access


## Managing library versions
Initially both libraries started with version 1.0
* if you add something to the library increment the smallest number: `1.0 -> 1.0.1`
* if you delete something, the compatibility is lost and you need to increment the middle version number: `1.0 -> 1.1`  
* The major version increment `1.0 -> 2.0` is reserved when a new major version of SWAN will be released

!! Failing to increase the version numbers after changes will make gradle think that it has the correct version, when it only has the old version

If you want to update `swansong` or `swaninterface`, go to their respective `build.gradle` files and update the library version. For example, if you want to change from `1.0.0` to `1.0.1`, please write the below command:
>libraryVersion = '1.0.1' 

Please note that you must update `swaninterface` upon changing `swansong` version since `swaninterface` is dependent on `swansong` compiled from the web.

## Development configuration
If you make changes to the swaninterface and swansong modules, you need to push them to the jcenter() as well.
Before calling the script, you need to set this values in the `local.properties` that you can find in your project structure when you open it with android studio:
The file looks something like this:
> sdk.dir=/opt/android-sdk

Then you add something like this:
> bintray.user=swan  
> bintray.apikey=<bintray_api>  
> bintray.gpg.password=<password for user swan>   

Ask developers for swan account password and api key.

After you set your credentials, you can run the scripts:
* Open Android Studio
* Go to Terminal and execute
* ./gradlew swansong:bintrayUpload
* ./gradlew swaninterface:bintrayUpload
* Alternatively, the gradlew and gradlew.bat is always in the project root folder



 
