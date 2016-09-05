## Welcome to the Azure Service Bus-Open-SDK   :)

This is a lightweight .NET Core library, which provides messaging support for Microsoft Azure Service Bus platform. 
By using of this library you can do standard message operations for Queues, Topics, Subsription and EventHub entities.
This library helps you implement messaging applications which run on Windows Desktop, UWP, Windows Phone, HoloLens, Xbox One and any other .NET Core compatible platform.

The API is aligned to Azure Service Bus (Desktop) SDK and implements transport providers for HTTP/S and AMQP.
HTTP/S transport is natively implemented in this SDK. AMQP transport provider used in this SDK is based on [Amqp Lite] (See also [on git](https://github.com/Azure/amqpnetlite)).


## Build Environment

### How to setup Build Environment?

* Download and Install .Net Core. Details [here](https://www.microsoft.com/net/core#windows)(https://www.microsoft.com/net/core#windows) 
* In order to run Unit Tests, create configuration file with name 'credentials.json' and add it to your unit test project. Please enter your Service Bus Connection String with manage rights under SbConnectionString name as shown below:

```Json
{
   "SbConnectionString": "Your Connection String with manage rights",
}
```
On start of unit tests the program will lookup the configuration file 'credentials.json' and read required settings. For this reason 'project.json' file is set to copy 'credentials.json' file to output folder. For more information please see property 'copyToOutput' in 'project.json'.

* Write "copyToOutput": "credentials.json" under buildOptions name in project.json file so, it will be copied automatically to binary (bin\Debug\netcoreapp1.0) folder.
```Json
{
  "version": "1.0.0-*",
  "buildOptions": {
    "emitEntryPoint": true,
    "copyToOutput": "credentials.json"
  }
```
* Reading from Setting class using ConfigurationBuilder and stored in Properties. For example 
 
```C#
public class Settings
    {
        public static string EndPoint { get; set; }
        static Settings()
        {
            string credentialsConfigFileName = "credentials.json";
            var builder = new ConfigurationBuilder();
            if (File.Exists(credentialsConfigFileName))
            {
                builder.AddJsonFile(credentialsConfigFileName);
                var cfg = builder.Build();
                EndPoint = cfg["SbConnectionString"];
          }
            else
                throw new Exception(@"Please provide the credentials for Service Bus entities in the config file ${credentialsConfigFileName}.");
        }
    } 
```
## Samples
### How to send message ?
* Create a Queue Client with connection string, Queue path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example,

```C#
public void SendMessageToQueue()
{
   var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
   var path = "queuename"; //Name of the Queue
   var protocol = "amqp"; //Protocol name, currently support http and amqp protocols 
   QueueClient client = QueueClient.FromConnectionString(connectionString, path, protocol);
   string key = "test";
   int value = 12345;
   Message msg = new Message ("Sample message")
      {
       Properties = { { key, value} }
      };
      client.Send(msg).Wait();
}
```
### How to read message ?
* Create a Queue Client with connection string, Queue path and Protocol.
* Give Receive Mode (ReceiveAndDelete or PeekLock). For example,
```C#
Public void ReadMessag()
{
   var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
   var path = "queuename"; //Name of the Queue
   var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
   QueueClient client = QueueClient.FromConnectionString(connectionString, path, protocol);
   while (true)
            {
                var rcvMessage = client.Receive(ReceiveMode.ReceiveAndDelete).Result;
                if (rcvMessage == null)
                    break;
            }
}
```
To see more samples go to [Samples](https://github.com/daenetCorporation/AzureServiceBus-Open-SDK/wiki/Samples) page.

### How to create a nuget package?
Add this to project.json file.
```Json
"scripts": {
  "postcompile": ["dotnet pack --no-build --configuration %compile:Configuration%"]
}
```
This will run the dotnet pack command which will pack build output produced after compilation into a NuGet package.

### How to reference nuget package?
Right-Click on project solution and select Manage NuGet Packages. From NuGet option add nuget packages.

