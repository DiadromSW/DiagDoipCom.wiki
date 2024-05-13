DiagCom represents a vehicle communication REST service based on Doip(IS013400)/UDS(ISO14229). It identifies on the local network vehicles that have Doip support and gives the possibility to run diagnostic services on detected vehicles. Identification is done by reading UDP Vehicle Identification Messages, that provide information about vehicle IP and VIN. Besides vehicle detection and running Diagnostic services, the service has few predefined vehicle operations, such as Clear and Read DTC and Read Battery Voltage. As well as a few logg-related endpoints as start/stop logging and extract logging for a specific vehicle.

The DiagCom service can be installed via Wix installer and run as windows service on http://localhost:5001/ with local system account. It can be also used as a library by importing DiagCom nuget or by using directly from the provided source code.

## How to get started with DiagCom in Visual Studio

1. Clone the repository [DiagDoipCom](https://github.com/DiadromSW/DiagDoipCom) and choose the branch <b>Master</b>
2. Set the DiagCom.RestApi as Setup Project and Build Solution.
3. Start in Debug or Release mode the RestApi project
4. Open Chrome or another browser and navigate to https://localhost:5001/index.html

A swagger page with API documentation of the DiagCom service will be loaded


## DiagCom Solution structure   

The provided solution has 8 main projects:

- DiagCom.RestApi - represents the Rest APi wrapper of DiagCom. It is responsible for starting the service on a specified host and resolving project dependencies.
- DiagCom.Commands - can be imported and used without RestApi. It contains predefined vehicle commands, connections and running context.
- DiagCom.Uds - Contains logic related to diagnostic services, and retries on the UDP level.
- DiagCom.Doip - Handles Doip Request/Response
- DiagCom.LocalCommunication - Contains connection logic and processing of Diagnostic messages received from vehicle
- DiagComSetup - The project is to build the DiagCom installer. Wixtoolset extension needs to be available in VS. This can be found in the Visual Studio tab Extension -> Manage Extensions
- Logging - has two methods to log both done via Nlog (https://nlog-project.org/). The first is logging into the log file "SystemLog.log". This logging begins when the DiagCom service starts. SystemLog logs the general flow for DiagCom. The configuration of the log rules is static in the "nlog.config" file in the RestApi project. The second logging method is for "Vin Logs" These logs ISO14229. The configuration is dynamic at LogHandler.StartLogging().
- CustomActions - There is a Cors certificate required to run DiagCom as Service. It is created as a custom action during DiagCom installation.