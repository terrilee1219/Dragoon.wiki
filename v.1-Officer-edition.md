The focus for v.1 of the Dragoon Officer edition is to create an MVP or a Minimally Viable Product.<br/> 
This version will only include the most important core feature that the App was designed for in the first place.<br/>
The desired launch date is mid February and so time is ticking...


The App will have the following pages/activities:

<table>
<tbody>
<tr>
<th>No.</th>
<th>Page</th>
<th>Comment</th>
</tr>
<tr>
<td>1</td>
<td>Launch page</td>
<td>This page is loaded when the app is loading up</td>
</tr>
<tr>
<td>2</td>
<td>Sign in</td>
<td>a. This is only loaded once when the app is loaded for the very first time<br />b. The officer details are stored in a database</td>
</tr>
<tr>
<td>4</td>
<td>Mode of transportation</td>
<td>a. This page is loaed every session<br />b. The information from this page is loaded on to the database archive</td>
</tr>
<tr>
<td>5</td>
<td>Main page</td>
<td>a. This is the main page that the officers will be staring at primarily<br />b. The map shows all the officers on duty as points</td>
</tr>
<tr>
<td>6</td>
<td>Alert detected</td>
<td>a. When the user signals Alert, all the CPS officers receive a push notification<br /> b. Or do some extra coding and only send it to the closest 2 or 3<br />d. If an officer accepts request, send the officer's unique id and action id to database to keep track of records (action id for accepting request is '2' for instance)<br />e. send push notification/update screen to other officers that an Alert request has been accepted by an officer</td>
</tr>
<tr>
<td>7</td>
<td>Stand by page</td>
<td>a. Buffer page to load route</td>
</tr>
<tr>
<td>8</td>
<td>Route page</td>
<td>a. google map page before starting navigation<br />b. Load basic user info on screen</td>
</tr>
<tr>
<td>9</td>
<td>Navigation</td>
<td>Google map navigation</td>
</tr>
<tr>
<td>10</td>
<td>Confirm page</td>
<td>a. Prompt data on the nature of the alert after certain amount of time have passed</td>
</tr>
</tbody>
</table>


The wireframe of the pages look as follows:

* **Launch page:**<br/>
<div align="center">
[[Images/LaunchPageOfficer.png | width=50]]
</div>
<br/>

* **Sign in page:**<br/>
<div align="center">
[[Images/SignInOfficer.png]]
</div>

* **Mode of transport page:**<br/>
<div align="center">
[[Images/ModeOfTransport.png]]
</div>

* **If vehicle selected:**<br/>
<div align="center">
[[Images/VehicleReg.png]]
</div>

* **Main page:**<br/>
<div align="center">
[[Images/Main.png]]
</div>

* **Alert Detected:**<br/>
<div align="center">
[[Images/AlertDetected.png]]
</div>


* **Stand by page:** <br/>
<div align="center">
[[Images/Standby.png]]
</div>

* **Map page:**<br/>
<div align="center">
[[Images/RouteToAlert.png]]
</div>

* **Navigation page:** <br/>
<div align="center">
[[Images/Navigation.png]]
</div>

