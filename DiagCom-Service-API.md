## DiagCom API
DiagCom Service Web API


### /VehicleCommunication/GetConnectedVehicles

#### GET
##### Summary:

Returns a list of connnected vehicles VINs

##### Description:

Identifies and establishes UDP and TCP-connections to respective connected vehicles.
            Broadcasted VINs received on UDP connections is cached and returned. Cached connections VIN will be returned for followed requests

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | JSON-Array of VINs currently connected vehicles |
| 409 | Generic vehicle communication error |

### /VehicleCommunication/ReadClearDTCs

#### POST
##### Summary:

Read vehicle's DTCs

##### Description:

Read vehicle's DTCs and runs clear operation if flag Erase is true before reading.
            If any ECU does not respond a physical request is sent. Result is merged with input ECUs and not responding ECUs are detected

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | JSON-array with JObjects containing detected DTCs on each ECU |
| 400 | Invalid input payload. |
| 409 | Generic vehicle communication error |

### /VehicleCommunication/GetDtcStatus

#### GET
##### Summary:

Get dtc status

##### Description:

Retrieve DTC extended data associated with defined DTC. Extended data consist of status and indicator. This api calls service 19 with subfunction 06.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Vin | query | Vehicle Identification Number | No | string |
| DtcId | query | Diagnostic Trouble Code Identifier | No | string |
| EcuAddress | query | Ecu Adress | No | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success. |
| 400 | Bad Request |
| 409 | Conflict |
| 412 | Client Error |

### /VehicleCommunication/RunDiagnosticSequence

#### POST
##### Summary:

Diagnostic Sequence operation

##### Description:

Creates a sequence of diagnostic services and runs them synchronous on specified vehicle.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Parsed results. |
| 400 | Invalid input payload. |
| 409 | Generic vehicle communication error |
| 412 | Client Error |
| 502 | Server Error |

### /VehicleCommunication/ReadBatteryVoltage/{vin}

#### GET
##### Summary:

Request battery voltage of a vehicle with specified VIN.

##### Description:

Reads the battery voltage of specified vehicle

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| vin | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Battery voltage of vehicle in millivolts. |
| 400 | Invalid VIN. |
| 409 | Generic vehicle communication error |

### /VehicleCommunication/RawDiagnosticSequence

#### POST
##### Summary:

Local diagnostic Sequence operation

##### Description:

Executes a sequence of diagnostic services.

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |
