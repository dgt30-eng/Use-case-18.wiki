**Use case 18** is dedicated to the automatic real-time notification of a bus stopping at an intercity bus stop and its subsequent start-up. The aim is to identify the place and time during which the vehicle is stopped.

The DGT3.0 platform will receive and send, via MQTT messaging, the entry and exit messages of vehicles at an interurban stop.

## Definitions
* Stop entry: The moment when a vehicle is detected to be within a radius of less than 300 metres of the location of a stop, where it is scheduled to stop for both commercial and technical reasons, before stopping.
* Intercity stop: location of a stop, both commercial and technical, of a vehicle on intercity lines in the middle of the road, outside bus stations that are properly equipped for loading and unloading passengers. These stops must be identified by the producers of the information.
* Departure from a stop: The moment at which a vehicle is detected to be outside a radius of more than 300 metres of the location of a stop where it is scheduled to stop for both commercial and technical reasons, after carrying it out.

The connection to the system will be made by subscribing to a topic configured in the MQTT broker of the DGT3.0 platform. The connection will require credentials with username and password for the client. The client will configure a clientId in the connection, which will be provided together with the access credentials. The broker will allow both the reception and the publication of messages.

The URLs to access the different functionalities are shown below, the publication (integration will take place in the preproduction environment) and the suscription (directly to the production environment):
| Mode | URL | Description |
|------|-----|-------------|
| Publication | <ssl://preproduction.cmobility30.es:8883> | Endpoint integration environment for publication |
| Suscription | <ssl://production.cmobility30.es:8883> | Endpoint for subscription |

Once suppliers successfully publish information in the preproduction environment, they will need to apply for production credentials.

## Funcionalidad del caso de uso 18

To this use case it will be possible to connect to subscribe to the information offered by the DGT3.0 platform, as well as to connect to send information to the platform. The MQTT interface will be used for both subscribing and publishing.[(Infomation)](https://github.com/dgt30-esp/General/wiki/MQTT).
Both connection modes are explained below.

### Publication
The producer will send the messages to the **in_usecase18_busstop** topic as they are generated.
To represent the information provided by the buses, the following attributes are proposed and will be modelled in JSON format:
  | Attribute | Description |
  |------|---------|
  | timestamp | ISO Timestamp of the instant of the event in UTC |
  | companyId | Unique company identifier |
  | actionId | Unique event identifier. It will be unique for the same stop and event, i.e. for a vehicle making a related entry and exit. |
  | lon | Geographical longitude of the stop in decimal degrees |
  | lat | Geographical latitude in decimal degrees of the stop |
  | eventTypeId | Event type: 2: entry; 3: exit |

An example of a correctly formed message to be sent to the system is shown below:
```json
{
  "timestamp": "2024-07-16T07:17:45.000Z",
  "companyId": 1,
  "actionId": "017bdb38-6151-4f76-bd9e-34376db36efa",
  "lon": -3.68563,
  "lat": 40.24298,
  "eventTypeId": 2
}
```
Description of the fields for the use case of "Bus stops" through the DGT 3.0 platform.

- **actionId** (Text): Unique identifier of an event.
- **timestamp** (UTC Date): Date and time in UTC format of the moment in which the event was generated. It needs to be a maximum of 30 seconds old with respect to UTC time.
- **lon** (Decimal number): longitude of WGS 84 type coordinates where the event has been generated.
- **lat** (Decimal number): latitude of WGS 84 type coordinates where the event has been generated.
- **eventTypeId** (Decimal number): Event type identifier
- **companyId** (Integer number) Publisher company identifier

#### Requirements for the publication of information
In order for the information provided by the producers to be useful, the following requirements are established:
* Delay of less than 5 seconds from the detection of the input to the sending of the message to DGT3.0.
* Message age less than 10 seconds.
* Location accuracy less than 5 metres.
* The producer must send an entry message to the stop and an exit message from the stop.
* In case an entry is received and not the corresponding exit, it shall be considered as an automatic exit after 10 minutes.
* Producers must send the messages from the manufacturer's platform.
* The manufacturer's platform will be responsible for providing the information correctly.

Publisher example accesible [here](https://github.com/dgt30-eng/General/wiki/MQTT#mqtt-publisher-example).

### Suscription
The consumer will subscribe to the topic(s) for which he/she is interested in collecting information. The nomenclature of the publication topics will be: **out_usecase18_ine.provinceId**, where provinceId will be the INE identifier of the province where the message affects.

Thus, if you are interested in a specific province, you will subscribe to the out_usecase18_ine/provinceId topic or, if you want to consume all the provinces, to the out_usecase18_ine/# topic.

Suscriber example accesible [here](https://github.com/dgt30-eng/General/wiki/MQTT#consumer-mqtt-example).

Example with MQTTExplorer:
<img width="1061" alt="image" src="https://github.com/user-attachments/assets/32b42917-9539-405b-ba06-93817119f1f4">

---
See more information and both modes connection example [here](https://github.com/dgt30-eng/General/wiki/MQTT).