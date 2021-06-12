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

<h3>UPDATE MACHINE SETTINGS</h3>

PUT
https://incubator-server.us-south.cf.appdomain.cloud/settings

Headers
Content-Type: application/json <br>

Body
```
{
   machine_id: String,
   ***and/or***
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

<h3>GET MACHINE SETTINGS</h3>

GET
https://incubator-server.us-south.cf.appdomain.cloud/settings

Headers
Content-Type: application/json <br>

Query Params
```
{
   machine_id: String
}
```

*********************************************************************************************************

<h3>SET INCUBATION</h3>

POST
https://incubator-server.us-south.cf.appdomain.cloud/incubation

Headers
Content-Type: application/json <br>

Body
```
{
   machine_id: String,
   start_date: String(format="YYYY-MM-DD HH:MM:SS")
}
```

*********************************************************************************************************

<h3>GET INCUBATION</h3>

GET
https://incubator-server.us-south.cf.appdomain.cloud/incubation

Headers
Content-Type: application/json <br>

Query Params
```
{
   machine_id: String
}
```

*********************************************************************************************************
<h3>GET NOTIFICATIONS</h3>

GET
https://incubator-server.us-south.cf.appdomain.cloud/notifs

Headers
Content-Type: application/json <br>

Query Params
```
{
}
```

Sample Response
```
{
    "message": "Success",
    "notifs": [
        {
            "_id": "9cc4ce49b2ec6a881ad554dc768b4378",
            "_rev": "2-fdb4c8aa1fa4ab158b42638e6f942c6a",
            "humidity": "H:71.0%",
            "machine_id": "machine101",
            "message": "Maximum temperature reached.",
            "notif_type": "max_temp_reached",
            "temperature": "T:41.9C  ",
            "timestamp": "2021-06-07 14:27:18",
            "title": "Scan Update",
            "type": "notification"
        },
        {
            "_id": "d53b47bf108ff2648926d80548b608ac",
            "_rev": "1-440bf3d80c0838447c8e60bb4524e460",
            "humidity": "H:91.0%",
            "machine_id": "machine101",
            "message": "Maximum humidity reached.",
            "notif_type": "max_humid_reached",
            "temperature": "T:35.9C  ",
            "timestamp": "2021-06-07 13:27:18",
            "title": "Scan Update",
            "type": "notification"
        }
    ],
    "status": "ok"
}
```

*********************************************************************************************************

<h3>GET REACHES (reach mix/max temp&&humid) </h3>

GET
https://incubator-server.us-south.cf.appdomain.cloud/reaches

Headers
Content-Type: application/json <br>

Query Params
```
{
}
```

Sample Response
```
{
    "message": "Success",
    "reaches": [
        {
            "_id": "9cc4ce49b2ec6a881ad554dc768b4378",
            "_rev": "2-fdb4c8aa1fa4ab158b42638e6f942c6a",
            "humidity": "H:71.0%",
            "machine_id": "machine101",
            "message": "Maximum temperature reached.",
            "notif_type": "max_temp_reached",
            "temperature": "T:41.9C  ",
            "timestamp": "2021-06-07 14:27:18",
            "title": "Scan Update",
            "type": "notification"
        },
        {
            "_id": "d53b47bf108ff2648926d80548b608ac",
            "_rev": "1-440bf3d80c0838447c8e60bb4524e460",
            "humidity": "H:91.0%",
            "machine_id": "machine101",
            "message": "Maximum humidity reached.",
            "notif_type": "max_humid_reached",
            "temperature": "T:35.9C  ",
            "timestamp": "2021-06-07 13:27:18",
            "title": "Scan Update",
            "type": "notification"
        }
    ],
    "status": "ok"
}
```

*********************************************************************************************************

<h3>GET LATES SCAN </h3>

GET
https://incubator-server.us-south.cf.appdomain.cloud/latest/scan

Headers
Content-Type: application/json <br>

Query Params
```
{
}
```

Sample Response
```
{
    "message": "Success",
    "scan": {
        "_id": "9cc4ce49b2ec6a881ad554dc768b4378",
        "_rev": "2-fdb4c8aa1fa4ab158b42638e6f942c6a",
        "humidity": "H:71.0%",
        "machine_id": "machine101",
        "temperature": "T:41.9C  ",
        "timestamp": "2021-06-07 14:27:18"
    },
    "status": "ok"
}
```

*********************************************************************************************************



