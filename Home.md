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

### How to reference nuget package?

## Samples

### How to send message to Queue?

* Create a Queue Client with connection string, Queue path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example, send Message with integer value 
````C#
public void SendToQueueUsingAmqp_Int32()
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
````

Similarly, send message to Queue using  Amqp and HTTP protocols and value Double, Float, Message Body, Message Id and so on

### How to read message from Queue?

* Create a Queue Client with connection string, Queue path and Protocol.
* Give Receive Mode (ReceiveAndDelete or PeekLock).
* Example
````C#
Public void ReadMessageFromQueue()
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
````
### How to send Object to Queue using Http Protocol?

* Create a Queue Client with connection string, Queue path and Protocol.
* Create Message with Properties, key and value.
* Create specified class object.
* Send Message using Queue Client. For example,

```C#
 public void SendToQueueUsingHttp_ClassObject()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            var qclient =  QueueClient.FromConnectionString(connectonString, path, protocol);
            string key = "test";
            int value = 12345;
            TestClass tClass = new TestClass("ServiceBussSdk", 123456);
            Message msg = new Message(tClass)
            {
                Properties = { { key, value } },
                MessageId = "12345"
            };
            qclient.Send(msg).Wait();
         }
```
Similarly, send to Topic using Http

### How to read Object from Queue using Http Protocol?

* Create a Queue Client with connection string, Queue path and Protocol.
* Receive message body as specified class. for example,

```C#
 public void ReadFromQueueUsingHttp_ClassObject()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            var qclient =  QueueClient.FromConnectionString(connectionString, path, protocol);
             var rcvMsg = qclient.Receive(ReceiveMode.ReceiveAndDelete).Result;
            TestClass classObject = rcvMsg.GetBody<TestClass>();
        }
```
Similarly, read from Topic using Http

### How to send Object to Queue using Amqp Protocol?

**Using DataContractSerializer**
* Create a Queue Client with connection string, Queue path and Protocol.
* Create a DataContractSerializer with type of specified class. 
* Write the object stream with the specified Stream.
* Read all characters from the Stream using StreamReader and store in string type variable.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example,
```C#
 public void SendToQueueUsingAmqp_ReadCustomBodyDataContractSerializer()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
            var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
            var dataConSer = new DataContractSerializer(typeof(TestClass));

            string key = "test";
            int value = 12345;
            TestClass tClass = new TestClass("ServiceBussSdk", 123456);

            using (MemoryStream stream = new MemoryStream())
            {
                dataConSer.WriteObject(stream, tClass);
                stream.Position = 0;
                using (StreamReader reader = new StreamReader(stream))
                {
                    string strMsg = reader.ReadToEnd();
                    Message msg = new Message(strMsg)
                    {
                        Properties = { { key, value } },
                        MessageId = "12345"
                    };

                    qclient.Send(msg).Wait();  
                }
            }
        }
```
**Using JsonConvert**
* Create a Queue Client with connection string, Queue path and Protocol.
* Create an object of your class and covert it into JSON string using JsonConvert.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example,
```C#
 public void SendToQueueUsingAmqp_CustomBodyJsonConvert()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
            var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
            string key = "test";
            int value = 12345;
            TestClass tClass = new TestClass("ServiceBussSdk", 123456);
            var strMgs = JsonConvert.SerializeObject(tClass);
            Message msg = new Message(strMgs)
            {
                Properties = { { key, value } },
                MessageId = "12345"
            };
            qclient.Send(msg).Wait();
        }
```
**Using XmlSerializer**
* Create a Queue Client with connection string, Queue path and Protocol.
* Serialize your object and convert it into XML string using StringWriter.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example,
```C#
public void SendToQueueUsingAmqp_CustomBodyXmlSerializer()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
            var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
            string key = "test";
            int value = 12345;
            TestClass tClass = new TestClass("ServicebussOpenSdk",522);
            XmlSerializer xmlSerializer = new XmlSerializer(typeof(TestClass));
            using (StringWriter textWriter = new StringWriter())
            {
                xmlSerializer.Serialize(textWriter, tClass);
                var txt =  textWriter.ToString();
                Message msg = new Message(txt)
                {
                    Properties = { { key, value } },
                    MessageId = "12345"
                };
                qclient.Send(msg).Wait();
            }
        }
```
Similarly, send object to Topic using Amqp

### How to read Object from Queue using Amqp Protocol?

**Using DataContractSerializer**
* Create a Queue Client with connection string, Queue path and Protocol.
* Receive the message as a Stream.
* Convert stream to string using DataContractSerializer and write it to MemoryStream using StreamWriter.
* Deserialize it to specified type. For example,
```C#
 public void ReadFromQueueUsingAmqp_ReadCustomBodyDataContractSerializer()
        {
                   var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
                    var path = "queuename"; //Name of the Queue
                    var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
                   var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
                    var rcvStrMsg = qclient.Receive(ReceiveMode.ReceiveAndDelete).Result;

                    Assert.True(rcvStrMsg != null);

                    var msgStream = rcvStrMsg.GetBodyStream();
                    dataConSer = new DataContractSerializer(typeof(string));
                    string msgAsString = dataConSer.ReadObject(msgStream) as string;
                    using (MemoryStream memStr = new MemoryStream())
                    {
                        using (StreamWriter sW = new StreamWriter(memStr))
                        {
                            sW.Write(msgAsString);

                            sW.Flush();

                            memStr.Position = 0;
                            dataConSer = new DataContractSerializer(typeof(TestClass));

                            TestClass rcvObj = dataConSer.ReadObject(memStr) as TestClass;
                            Assert.True(rcvObj != null);
                        }
                    }  
                }
            }
        }
``` 
**Using XmlSerializer**
* Create a Queue Client with connection string, Queue path and Protocol.
* Receive message body as string and deseserialize it to specified type. For example,
```C#
public void ReadFromQueueUsingAmqp_CustomBodyXmlSerializer()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
            var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
            var rcvMsg = qclient.Receive(ReceiveMode.ReceiveAndDelete).Result.GetBody<string>();
            using (StringReader textReader = new StringReader(rcvMsg))
            {
                var rcvObj = xmlSerializer.Deserialize(textReader) as TestClass;
            }  
        }
```

**Using JsonConvert**
* Create a Queue Client with connection string, Queue path and Protocol.
* Receive message body as string and deserialize it to specified type. For example,
```C#
public void ReadFromQueueUsingAmqp_CustomBodyJsonConvert()
        {
           var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "amqp"; //Protocol name, currently support http and amqp protocols
            var qclient = QueueClient.FromConnectionString(Settings.EndPoint, path, protocol);
            var rcvMsg = qclient.Receive(ReceiveMode.ReceiveAndDelete).Result.GetBody<string>();
            TestClass rcvObj = JsonConvert.DeserializeObject<TestClass>(rcvMsg);
        }
```
Similarly, read from Topic using Amqp

### How to send message to Topic?

* Create a Topic Client with connection string, Topic path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Topic Client. For example, send Message with integer value 
````C#
public void SendToTopicUsingHttp_Int32()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var topicName= "tipicname"; //Name of the Topic
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            TopicClient topicClient = TopicClient.FromConnectionString(connectionString, topicName, protocol);
            string key = "test";
            int value = 12345;
            Message msg = new Message("Sample message")
            {
                Properties = { { key, value } }
            };
            topicClient.Send(msg).Wait();
      }
````

Similarly, send message to Topic using Amqp and HTTP protocols with value Double, Float and so on. 

### How to receive message from Subscription ?

* Create a Subscription Client with connection string, Topic path, Subscription name and Protocol.
* Give Receive Mode (ReceiveAndDelete or PeekLock).
* Example
````C#
Public void ReceiveMessageFromSubscription()
{
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var topicName = "topicName"; //Name of the Topic
            var subName = "subscription"// Subscription name in specified Topic
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            SubscriptionClient client = SubscriptionClient.FromConnectionString(connectionString, topicName, subName, protocol);
            while (true)
            {
                Message rcvMessage = client.Receive(ReceiveMode.ReceiveAndDelete).Result;
                if (rcvMessage == null)
                    break;
            }
}
````

### How to send message to EventHub?

* Create an Event Hub Client with connection string, Event Hub path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Event Hub Client. For example, send Message using Http protocol
````C#
public void SendToEventHubUsingHttp()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var eventHubName= "eventHubName"; //Name of the Event Hub
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            EventHubClient eventHubClient = EventHubClient.FromConnectionString(Settings.EndPoint,eventHubName, protocol);
            string key = "test";
            int value = 12345;
            Message msg = new Message("Sample message")
            {
                Properties = { { key, value } }
            };
            eventHubClient.Send(msg).Wait();
        }
````

Similarly, send Message to Event Hub using Amqp protocols. 

### How to Abandon and Complete message?

**Abandon Message**

* Create a Queue Client with connection string, Queue path and Protocol.
* Abandon the message with Queue Client.
* Example 

````C#
 public void RcvAbandonFromQueueUsingHttp()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            var qclient =  QueueClient.FromConnectionString(connectionString, path, protocol);
            var rcvMsg = qclient.Receive(ReceiveMode.PeekLock);
            qclient.Abandon(rcvMsg);
            rcvMsg = qclient.Receive(ReceiveMode.PeekLock);
        }
````

**Complete Message**

* Create a Queue Client with connection string, Queue path and Protocol.
* Complete the message with Queue Client.
* Example 
````C#
public void RcvCompleteFromQueueUsingHttp()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "http"; //Protocol name, currently support http and amqp protocols
            var qclient =  QueueClient.FromConnectionString(connectionString, path, protocol);
            var rcvMsg = qclient.Receive(ReceiveMode.PeekLock);
            qclient.Complete(rcvMsg);
            rcvMsg = qclient.Receive(ReceiveMode.PeekLock);
        }
````
### How to select protocol?


