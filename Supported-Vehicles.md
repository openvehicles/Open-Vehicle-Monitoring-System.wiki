# Model List

| Manufacturer | Model      | Code    |         |         |
| ------------ |:----------:|:-------:|:-------:|:-------:|
| Tesla        | Roadster   |
| Mitsubishi   | emiev      |
| Nissan       | Leaf       | [open](https://github.com/openvehicles/Open-Vehicle-Monitoring-System/blob/master/vehicle/OVMS.X/vehicle_nissanleaf.c)

# Feature List

The following lists the current vehicle features

| Feature                     | Leaf    |         |         |         |
| --------------------------- |:-------:|:-------:|:-------:|:-------:|
| Year                        | 2011/12 | 2013    | 2014/5  | 2016    |
| Module version              | 1.5     |         |         |         |
| Get range                   |         |         |         |         |
| Get charging status         | Yes     |         |         |         |
| Get climate control status  | Yes     |         |         |         |
| Get battery charge level    |         |         |         |         |
| Get battery temperature     |         |         |         |         |
| Get speed                   | No      |         |         |         |
| Get VIN                     | No      |         |         |         |
| Get ambient temperature     | [NL1]   |         |         |         |
| Aux 12v battery voltage     |         |         |         |         |
| Traction battery voltage    |         |         |         |         |
|                             |         |         |         |         |
| Start/Stop charge           | [NL2]   |         |         |         |
| Set        charge timer     |         |         |         |         |
| Start/Stop climate control  | [NL3]   | Yes     |         |         |
| Set   climate control timer | Yes     |         |         |         |
| Attach to homelink          | Yes     |         |         |         |
|                             |         |         |         |         |
| Battery charge level alert SMS | Yes  |         |         |         |

[NL1]: Problem with getting ambient temperature (see [code](https://github.com/openvehicles/Open-Vehicle-Monitoring-System/blob/master/vehicle/OVMS.X/vehicle_nissanleaf.c))<br>
[NL2]: Only start charging supported<br>
[NL3]: On 2011/12 cars remote climate control only available when vehicle is charging as needs telemetry control unit to be active.  Can be solved by modifying hardware (see [code](https://github.com/openvehicles/Open-Vehicle-Monitoring-System/blob/master/vehicle/OVMS.X/vehicle_nissanleaf.c))