The [SolidEdge.Community](http://www.nuget.org/packages/SolidEdge.Community) package imports a PowerShell script named SolidEdge.Community.psm1 into your project on startup. This script adds several console commands that aide in Solid Edge development.  To access the console inside Visual Studio. Navigate to Tools -> NuGet Package Manager -> Package Manager Console. 

| Commands      | Description |
|------------------------------------------------------------|-------------|
| [Register-SolidEdgeAddIn](#register-solidedgeaddin) | Registers an addin. |
| [Unregister-SolidEdgeAddIn](#unregister-solidedgeaddin) | Unregisters an addin. |
| [Set-DebugSolidEdge](#set-debugsolidedge) | Configures the project to start Solid Edge upon debugging. |
| [Install-SolidEdgeAddInRibbonSchema](#install-solidedgeaddinribbonschema) | Adds Ribbon.xsd to project. |
| [Start-SolidEdge](#start-solidedge) | Starts a new instance of Solid Edge. |
| [Stop-SolidEdge](#stop-solidedge) | Terminates the active instance of Solid Edge. |

## Register-SolidEdgeAddIn
Registers the addin for Solid Edge x86 and Solid Edge  x64 on the development machine.

![](https://raw.githubusercontent.com/SolidEdgeCommunity/SolidEdge.Community/master/media/Register-SolidEdgeAddIn.png)

## Unregister-SolidEdgeAddIn
Unregisters the addin for Solid Edge x86 and Solid Edge x64 on the development machine.

![](https://raw.githubusercontent.com/SolidEdgeCommunity/SolidEdge.Community/master/media/Unregister-SolidEdgeAddIn.png)

## Set-DebugSolidEdge
Configures the selected project to start Solid Edge and debug your addin.

![](https://raw.githubusercontent.com/SolidEdgeCommunity/SolidEdge.Community/master/media/Set-DebugSolidEdge.png)

![](https://raw.githubusercontent.com/SolidEdgeCommunity/SolidEdge.Community/master/media/ProjectSettings-Debug.png)

## Install-SolidEdgeAddInRibbonSchema
Adds a Ribbon.xsd to your project. This XSD contains definitions that validate any user created Ribbon XML. The validation happens real-time in Visual Studio. If you later decide that you do not want the XSD, simply delete it from your project.

![](https://raw.githubusercontent.com/SolidEdgeCommunity/SolidEdge.Community/master/media/Install-SolidEdgeAddInRibbonSchema.png)

## Start-SolidEdge
Starts a new instance of Solid Edge and makes it visible to the user.

## Stop-SolidEdge
Stops a running instance of Solid Edge.