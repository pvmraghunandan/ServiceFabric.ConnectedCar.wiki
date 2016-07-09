Connected Car solution PoC using Azure Service Fabric

The Architecture of solution is as shown below

![](https://github.com/pvmraghunandan/ServiceFabric.ConnectedCar/blob/master/Architecture.jpg)

The Components are

1. Front End : Accepts Requests and forwards to the stateful client gateway by choosing partitions randomly
2. Client Gateway : Accepts incoming requests and sends the command to the device.
3. Telemetry : Handles telemetry processing using IotHub. Represents stateful service that activates listener to the Iot Hub for incoming message processing.
4. Device Actor : Actor Implementation for Device.

For details on configuration, refer to Help Document in the solution