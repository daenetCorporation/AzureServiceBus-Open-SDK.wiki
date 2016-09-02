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
