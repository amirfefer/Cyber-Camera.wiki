# Configurations
The configuration stores within `conf.ini`
## Connection
**port** - The server port <br>
**ip** - The IP binding; `0.0.0.0` for listening to all IP addresses. for local use, enter your local IP  
### HTTPS connection
You have to create self sign certificate in order to use https, you can do this with openssl via linux terminal
`$openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365`<br>
You can generate self sign cert via generators like [this](http://www.selfsignedcertificate.com/) (Not recommended). <br>
**https** - yes/false - enable HTTPS connection <br>
**certificate** Path for cert file, fill it only if you enabled HTTPS <br>
**key** Path for private key file, fill it only if you enabled HTTPS <br>
## User
HTTP basic auth require username and password. The password need to be hashed by SHA224 [generator](http://www.miniwebtool.com/sha224-hash-generator) for example, username is Joe, and password is Doe
therefore enter `Joe = SSH224(Doe)`
## Mailer
The examples in the following fields suits for gmail configurations <br>
**to** - Email addresses for email notifications, separated by comma e.g joe@example.com,doe@example.com <br>
**smtp** - SMTP server e.g smtp.googlemail.com <br>
**port** - SMTP port e.g 465 <br> 
**username** - Username for SMTP server <br>
**password** - Password for SMTP server <br>
## File
**videos** - Directory path for saved videos <br>
**photos** - Directory path for saved images <br>
## Video
**camera** - The chosen camera, the default is 0. if you have more then one camera installed in your system, enter 2/3 and so on<br>
**fps** - The FPS for recording video <br>
**min_movement_object** - Set the min object size for movement detection. default is 2500. For smaller object detection, decrease it, and vice versa. <br>
## Notifications
For now there are two services for push notifications: <br>
**pushover** - Pushover is an app for android and ios. [Register](https://pushover.net/) and download the app. Fill here your user key. <br>
**bxc** - boxcar is a service for push notification [Register](https://boxcar.io/) and download the app, enter here your ID.
## Sound 
**alarm** - Path for alarm sound (WAV file)
## Cloud
To configure cloud service (Dropbox for now), go to Cloud tab in web UI, and follow the instructions.


