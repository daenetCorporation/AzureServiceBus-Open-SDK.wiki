## Welcome to the Azure Service Bus-Open-SDK   :)

This is a lightweight .NET Core library, which provides messaging support Microsoft Azure Service Bus platform. 
By using of this library you can do standard message operations for Queues, Topics, Subsription and EventHub entities.
By using of this library you can implement messaging applications which run on Windows Desktop, UWP, Windows Phone, HoloLens, Xbox One and any other .NET Core compatible platform.

The API is aligned to Azure Service Bus (Desktop) SDK and implements transport providers for HTTP/S and AMQP.
HTTP/S transport is natively implemented in this SDK. AMQP transport provider used in this SDK is based on [Amqp Lite] (See also [on git](https://github.com/Azure/amqpnetlite)).


## Build Environment

### How to setup Build Environment?

* Download and Install .Net Core. Details [here](https://www.microsoft.com/net/core#windows)(https://www.microsoft.com/net/core#windows) 
* Create credentials.json file and paste your Service Bus Connection String, Queue Name and Topic Name under SbConnectionString, QueueName and TopicName, for example
```Json
{
   "SbConnectionString": "Your Connection String with manage rights",
   "RequiredEntities":{
      "QueueName0":"Your Queue Name",
       ....
      "QueueName18":"Your Queue Name",
      "TopicName0":"Your Topic Name",
       ....
      "TopicName15":"Your Topic Name"
    }
}
```
* That credentials.json file should be in binary (bin\Debug\netcoreapp1.0) folder as well as in project solution.
Right now, the project build does not copy that file from project root to bin folder. That's why it should be copied manually. Or, write "copyToOutput": "credentials.json" under buildOptions name in project.json file so, it will be copied automatically.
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
        public static string Queue0 { get; set; }
        .......
        public static string Queue17 { get; set; }
        public static string Topic0 { get; set; }
        ........
        public static string Topic14 { get; set; }
        static Settings()
        {
            string credentialsConfigFileName = "credentials.json";
            var builder = new ConfigurationBuilder();
            if (File.Exists(credentialsConfigFileName))
            {
                builder.AddJsonFile(credentialsConfigFileName);
                var cfg = builder.Build();
                EndPoint = cfg["SbConnectionString"];
                var entities = cfg.GetSection("RequiredEntities");
                Queue0 = entities["QueueName0"];
                .....
                Queue17 = entities["QueueName17"];
                Topic0 = entities["TopicName0"];
                ......
                Topic14 = entities["TopicName14"];
          }
            else
                throw new Exception(@"Please provide the credentials for Service Bus entities in the config file ${credentialsConfigFileName}.");
        }
    } 
```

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

