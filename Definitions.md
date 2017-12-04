<ul>
 <li><b>Visitor</b>- unidentified user accessing app</li>
 <li><b>User</b> - a User is defined by an Id, username, password, email, avatar, a list of labs, a list of devices </li>
  <li><b>Lab</b> - a Lab is a group of devices. It has a name, a list of associated device, an associated user.</li>
 <li><b>Device</b> - a Device is defined by an Id, name, type, list of dataSources, An associated Lab, an associated User</li>
  <li><b>Dashboard</b> - a Dashboard allows to display differents Charts showing data from different Devices or external sources</li>
  <li><b>Chart</b> - a visualisation of sensor data (line chart, bar chart, radio buttons, leds, video feedback, image feedback ?) </li>
  <li><b>Landing Page</b></li> - The Landing page is the first page a Visitor will see. a User first page should be a Dashboard.
<li><b>Sensor Data</b></li> - Sensor Data is the input of every Chart. Could be a Json file or other kind of data type.
</ul>
