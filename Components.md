<h1>Components</h1>
<p>Add components that you think should go in each container together with a short description of the purpose of the component</p>

<table><tr><td><b>Containers</b></td>
<td><b>@JazyLabs</b></td>
<td><b>@cupidcoder</b></td>
<td><b>@mmckalan</b></td>
<td><b>@irbe</b></td>
<td><b>Example</b></td></tr>


<tr><td><b>Landing Page</b></td>
<td>C: DescriptionPanel, Purpose: show name of the app, short description, a fitting Background and Navlink towards GetStarted and in the future Register Page</td>
<td>
    <ul>C: App Overview panel
        <li> Purpose: The landing page can tackle US1 and US2. </li>
        <li> A welcome big text with a catchy phrase and nice background image and two buttons (learn more and get started) </li>
       <li> (learn more) takes the user down the page consisting of different sections; each section containing and explaining a brief feature of the app (each section would have nice a background and related graphics/icon) </li>
       <li> The last section can contain a GIF(showing a basic application of the app); this would probably be added after the dashboard is completed or almost completed, and then the (get started) button again that takes the user to the dashboard </li>
    </ul>
</td>
  <td>
    <li>C: Description Panel</li>
    <li>Purpose: A quick view of the app, features and a button to get started. Some image could be too.</li>
  </td>
<td><ul><li>C: DescriptionPanel, Purpose: show name of the app, short description, some image</li>
<li>C: MenuPanel, Purpose: hold buttons(?) for the different options- login, help, watch demo</li>
</ul></td>
<td><ul><li>C: Description Panel, Purpose: short description of the app</li>
<li>C: Help Button, Purpose: Allow user access app's help page</li></ul></td></tr>

<tr><td><b>NavBar</b></td>
<td>NavBar is always visible and contains: links to Dashboard and GetStarted Components and later to Login/register. It'll contain Navlinks it is a react-router component allowing Navigation</td>
  <td>
    <li>Fixed. Links to Landing Page, About, Get Started, Components, Help. Later Login/LogOut/Register</li>
  </td>
<td></td>
<td></td>
<td></td></tr>

<tr><td><b>HelpPage</b></td>
<td>Step by step Tutorial with screenshots. Could be at first a stateless component and then we if we want to do a interactive tutorial can be transformed into a more complex component.</td>
<td>
  <li>FAQs, Some Tutorial, even could be a video.</li>
</td>
<td></td>
<td><ul><li>C: DescriptionPanel, Purpose: Hold descriptions of help topics, possibly in collapsible form, each
identified by header</li></ul></td>
<td></td></tr>

<tr><td><b>Dashboard</b></td>
<td>It is composed of 2 Main Components:
- DevicePanel
- VizPanel
Eaxh one of them contains an ActionPanel, A list and items. 
The DevicePanel contains:
- DeviceList which display Devices
- ActionPanel with specific Device actions
The VizPanel contains:
- VizList which is a draggable grid sytem displaying ShallowViz or Viz (they might be same component after refactor)
- ActionPanel with specific Viz actions
</td>
<td></td>
<td></td>
<td><ul><li>C: UserInfoPanel, Purpose: hold other user related components, like logout button,user avatar,possibly access to saved charts, etc.</li>
<li>C: DisplayPanel, Purpose: hold Chart components</li>
<li>C: ControlPanel, Purpose: hold components that allow adding/removing devices, charts, selecting sensors, etc.</li>
<li>C: MenuPanel, Purpose: hold buttons that allow user access help pages, demo, aboutPage</li>
<li>(possibly)C: HelpModeButton, Purpose: enable help mode where when user hovers over some component,
a pop-up field with help appears</li></ul></td>
<td></td></tr>

<tr><td><b>Footer</b></td>
<td>TBD..</td>
<td></td>
<td></td>
<td></td>
<td></td></tr></table>
