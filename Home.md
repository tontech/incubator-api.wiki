Welcome to the incubator-api wiki!

<h3>Signin</h3>

POST
https://ae93d7f8.us-south.apigw.appdomain.cloud/appid/auth

Headers
Content-Type: application/json <br>
X-IBM-Client-Id: 2c25fe40-a789-409d-b451-054b687605eb <br>

Body
```
{
   username: user@gmail.com,
   password: userpass
   action: ‘signin’,
   channel: “pos”,
   pos_id: “”
}
```

*********************************************************************************************************
