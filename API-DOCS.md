Welcome to the incubator-api wiki!

<h3>CREATE MACHINE SETTINGS</h3>

POST
https://incubator-server.us-south.cf.appdomain.cloud/settings

Headers
Content-Type: application/json <br>

Body
```
{
   machine_id: String,
   humidity_min: Float,
   humidity_max: Float,
   temperature_min: Float,
   temperature_max: Float,
   incubation_days: Int,
   tilting_interval: Float(in hours),
   heater: Boolean(Default=False),
   heater_fan_motor: Boolean(Default=False),
   humidifier: Boolean(Default=False),
   humidifier_fan_motor: Boolean(Default=False)
}
```

*********************************************************************************************************

<h3>CREATE MACHINE SETTINGS</h3>

POST
https://incubator-server.us-south.cf.appdomain.cloud/settings

Headers
Content-Type: application/json <br>

Body
```
{
   machine_id: String,
   humidity_min: Float,
   humidity_max: Float,
   temperature_min: Float,
   temperature_max: Float,
   incubation_days: Int,
   tilting_interval: Float(in hours),
   heater: Boolean(Default=False),
   heater_fan_motor: Boolean(Default=False),
   humidifier: Boolean(Default=False),
   humidifier_fan_motor: Boolean(Default=False)
}
```

*********************************************************************************************************
