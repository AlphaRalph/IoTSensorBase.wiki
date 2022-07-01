Welcome to the IoTSensorBase wiki!

This project can be devided into three parts.
* programming Python
* programming C#
  open topics: max batchsize
               timestamp when data was sent
aws iot reference architecture
* working in AWS-Cloud

Python is used to connect to various sensors and gather data.
Sensordata is stored in a Mongo-DB.

A DeviceGateway was created in C# to connect to various inbound-Channels.
In a first step only a MongoDbInboundChannes was created.
Data read by DaviceGateway are forwarded to an outbound-Channel.
In this case the outbound-Channel connects to AWS-Cloud.

![flowchart][onRaspberry]

[onRaspberry]:images\onRaspberry.png
