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
The format of data for the following function calls(value parameter):  
`AbstractSwanSensor.putValueTrimSize(final String valuePath, final String id, final long now, final Object value):`