## Build 

Requirements:
 * Windows 10/11 64-bit
 * Unity 2022.2.4f (Windows Universal Platform and I2CPP Feature Packs)
 * Visual Studio 2019 or higher

### Instructions

<ol>
  <li>Clone the project into a directory of your choice.</li>
  <li>Get the Mixed Reality Feature Tool from <a href="https://www.microsoft.com/en-us/download/details.aspx?id=102778">here</a> and open it.</li>
  <li> Select the project path in the window: <br/>
    <p align="center">
        <img src="projsel.png" style="max-width: 50vw; padding:15px;"/>
    <p/>
  </li>
  <li>Hit "Discover Features".</li>
  <li> Select the following items to include (Ensure the correct version!): <br/>
    <p align="center">
        <img src="featuresel.png" style="max-width: 50vw; padding:15px;"/>
    <p/>
  </li>
  <li>Hit "Get Features".</li>
  <li>Hit "Import".</li>
  <li>Hit "Approve".</li>
  <li>Close the toolkit.</li>
  <li>Open the project in Unity. If you encounter any import issues hit "continue".</li>
  <li>After the project opened you need to add the "TextMesh Pro" assets.
    <p align="center">
        <img src="tmpro.png" style="max-width: 50vw; padding:15px;"/>
    <p/>
  </li>
  <li>On the new opened dialog select "Import".</li>
  <li>Open the "IMP-Scene" which you can find in the scenes folder.</li>
  <li>You should now be able to test the application inside the editor (given a server instance is running).
    <ul>
        <li> The IMPConfiguration prefab in the scene allows you to specify server ip and port. </li>
    </ul>
  </li>
  <li>To build the application for a Hololens 2 device goto "File" -> "Build" and select the settings accordingly:
      <p align="center">
        <img src="buildcfg.png" style="max-width: 50vw; padding:15px;"/>
      <p/>
  </li>
  <li>Hit build to create the Visual Studio Project.</li>
  <li>Open the Visual Studio Project.</li>
  <li>Open the project properties: Go to Debugging and select "Remote Debugger". Now you should be able to type in the name of your Hololens 2 device.</li>
  <li>Run the application.</li>
</ol> 