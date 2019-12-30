The version 1 of the officer app is only going to be the bare minimum of the full set of features that is proposed for the final version. ONLY the central security station receives the alert signals and relays the information to the officers on the ground.<br/> Below is the workings of the bare minimum MVP for the Officer edition:

- the Alert signal (which includes location, user id) from the user is directed to our server and the server notifies the security central station
- the central station receives the location and the basic user information from our server and the ground station alerts the CPS officers on duty using the communication medium already in use such as walkie talkies

The Officer edition of Dragoon for version 1 is a very simple app that simply receives location and user information.<br/>
The wireframe for the app looks as follows:

- **Landing page:**
<div align="center">
[[Images/landingPage.png]]
</div>


- **No alerts received yet:**
<div align="center">
[[Images/NoAlert.png]]
</div>

- **First Alert received:** <br/>
The request is displayed like a message. The page is refreshed multiple times per minute to update the time stamp on the messages
<div align="center">
[[Images/firstAlert.png]]
</div>

- **Multiple requests:**
<div align="center">
[[Images/thirdAlert.png]]
</div>
