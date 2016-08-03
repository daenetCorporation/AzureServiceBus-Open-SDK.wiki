## Welcome to the Azure Service Bus-Open-SDK :)

This is a lightweight .NET Core library, which provides messaging support Microsoft Azure Service Bus platform. 
By using of this library you can do standard message operations for Queues, Topics, Subsription and EventHub entities.
By using of this library you can implement messaging applications which run on Windows Desktop, UWP, Windows Phone, HoloLens, Xbox One and any other .NET Core compatible platform.

The API is aligned to Azure Service Bus (Desktop) SDK and implements transport providers for HTTP/S and AMQP.
HTTP/S transport is natively implemented in this SDK. AMQP transport provider used in this SDK is based on [Amqp Lite] (See also [on git](https://github.com/Azure/amqpnetlite)).

## How to setup Build Environment?

1. Step 1.	Download and Install .Net Core. Details [here](https://www.microsoft.com/net/core#windows)(https://www.microsoft.com/net/core#windows)
 
Step 2.	Create credentials.json file and past Connection String under SbConnectionString name, for example
{
"SbConnectionString": "Your Connection String"; 
}
Step 3.	That credentials.json file should be in binary (bin\Debug\netcoreapp1.0) folder as well as in project.
Step 4.	Reading connection string from Setting class and stored in its Properties EndPoint



