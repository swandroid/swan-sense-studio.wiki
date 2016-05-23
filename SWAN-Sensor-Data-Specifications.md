## Introduction

Initially SWAN was designed to take a single value from the sensor data. The value should be a primitive type such as Integer, Float, Double. This constraint applies because SWAN evaluation engine allows the programmer to perform MIN, MAX and AVERAGE operations on given sensor data. Also, History reduction is important when using the single value.  

## Limitations
By adding multiple sensors, it became clear that taking a single value is not scalable enough. The further changes were delayed by adding multiple value paths to the sensor implementation. A clear example was accelerometer data: You will probably need the values for all 3 axis: x, y, z. And you need to register 3 expressions for each value path. The limitation can no longer be avoided after implementing Beacon Sensors, because now we need to add a full array of beacon identifiers under the same timestamp,  the key-value to provide individual temperature data or even key-array of values if we want the accelerometer data from all beacons.  

## Requirements
* _Support multiple sensors of the same type(beacon sensor)_
* _Support multiple values for each sensor_
* _Provide scheme for single sensor single value data_
* _Provide implementation for Evaluation Engine Application_

## Specifications
Changing the current structures used in Swan for handling sensor data will most likely have a domino effect, causing the framework to break in many places, which will be very difficult to fix. 

My solution for this problem is to create a meta structure, let's call it SwanNode, that can embody many types of sensors. Therefore, a beacon will be represented as a SwanNode having multiple sensors, instead of being represented as a sensor itself. The same goes for smartwatches and other types of devices.

By doing so, we wrap the current functionality of Swan instead of changing it, which in my opinion will be easier to implement and will make Swan more customizable in the long term.

### Tentative Representation in Swan-song
The recommended format for each type of sensor:

1. Single Sensor Single Value(sensor name = stepcounter):
   * Register an expression: `self@stepcounter:steps{ANY, 1000}`
   * Sensor Implementation: Use `putTrimValue()` with a single value

2.  Single Sensor, Multiple Values(sensor name = accelerometer):
    * Register an expression with value path: `self@accelerometer:x{ANY, 1000}`
    * Sensor Implementation: Use `putTrimValue()` with a single value

3. Multiple Sensor, Single Value(Beacon Distance):
    * Use BeaconDiscoverySensor to get a list beaconIDs: `self@beacon_discovery:ibeaconuuid{ANY, 10}`. Note this expressions can not be evaluated by Evaluation Engine, because it outputs an array instead of a single value
    * Register individual expressions with one valuepath for each BeaconID:      
       * `beaconID@beaconDistance:distance{ANY,1000}`

4. Multiple Sensor, Multiple Values(sensor name = Beacon Accelerometer):
    * Use BeaconDiscoverySensor to get a list beaconIDs: `self@beacon_discovery:ibeaconuuid{ANY, 10}.` Note this expressions can not be evaluated by Evaluation Engine, because it outputs an array instead of a single value
    * Register individual expressions with individual valuepaths for each BeaconID: 
         * `beaconID@beacon_movement:x{ANY,1000}`
         * `beaconID@beacon_movement:y{ANY,1000}`
