# List of common topics & descriptions

Structure **S** contains the raw topic messages


## _cmd_vel

_cmd_vel is the commanded velocity topic that PACMOD subscribes to.

| Field Name       | Desc                              | Units                      |
|------------------|-----------------------------------|----------------------------|
| Rosbag Timestamp | Time                              | epoch time in nano seconds |
| linear - x       | cmd linear velocity in x          | m/s                        |
|  linear - y      | cmd linear velocity in y (unused) | m/s                        |
| linear - z       | cmd linear velocity in z (unused) | m/s                        |
| angular.x_1      | cmd ang. velocity in x (unused)   | rad/s                      |
| angular.y_1      | cmd ang. velocity in y (unused)   | rad/s                      |
| angular.z_1      | cmd ang. velocity in z            | rad/s                      |

Basically only linear.x and angular.z is important.

## _filtered_accel

## _imu_data

IMU data is the same as the IMU data in corrimu; however, is multiplied by the sampling frequency to get correct units.

| Field Name             | Desc              | Units                      |
|------------------------|-------------------|----------------------------|
| Rosbag Timestamp       | Time              | epoch time in nano seconds |
| angular_velocity - x1  | Angular Velocity  | rad/s                   |
|  angular_velocity - y1 |  Angular Velocity | rad/s                   |
| angular_velocity - z1  | Angular Velocity  | rad/s                   |
| linear_accel - x2      | linear accel      | m/s^2                   |
| linear_accel - y2      | linear accel      | m/s^2                   |
| linear_accel - z2      | linear accel      | m/s^2                   |


## _navsat_fix

GPS Data. Latitude, Longitude, Altitude. Straight Forward.

## _navsat_odom

(empty dataset, unsure why)

## _novatel_data_bestpos

correct GPS data from IMU. Sane Latitude, Longitude, and Altitude. 

## novatel_data_inspvax

Includes corrected GPS data (I believe) + IMU data.

| Field Name       | Desc                  | Units                      |
|------------------|-----------------------|----------------------------|
| Rosbag Timestamp | Time                  | epoch time in nano seconds |
| Latitude         | Earth Lat.            | Deg                        |
| Longitude        | Earth Long.           | Deg                        |
| Altitude         | Earth Alt.            | Deg                        |
| North Velocity   | North facing velocity | m/s                        |
| East Velocity    | East facing velocity  | m/s                        |
| Up Velocity      | Up facing velocity    | m/s                        |
| roll             | see doc               | see doc                    |
| pitch            | see doc               | see doc                    |
| azimuth          | see doc               | see doc                    |

See Doc: [Novatel Website](https://www.novatel.com/solutions/attitude/)

## _pacmod_as_rx_accel_cmd

Commanded Throttle Input to vehicle. Main data is in f64_cmd. Rarely used, better topic is _pacmod_parsed_tx_accel_rpt.
## _pacmod_parsed_steer_rpt



| Field Name       | Desc            | Units                      |
|------------------|-----------------|----------------------------|
| Rosbag Timestamp | Time            | epoch time in nano seconds |
| Manual Input     | User Input      | rad                        |
| Command          | Commanded Input | rad                        |
| Output           | Output          | rad                        |



## _pacmod_parsed_tx_turn_rpt

Turn Signal report

* 1 - no turn signal
* 0 - left turn signal
* 2 - right turn signal

## _pacmod_parsed_tx_vehicle_speed_report

| Field Name       | Desc                         | Units                      |
|------------------|------------------------------|----------------------------|
| Rosbag Timestamp | Time                         | epoch time in nano seconds |
| vehicle_speed    | speed calculated from wheels | mph                        |

 


