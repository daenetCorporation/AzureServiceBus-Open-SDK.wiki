###HTTP protocol returns string 

HTTP returns always string, if you want to compare it with integer, double or some other .Net types firstly you have to convert to specified .Net type and then compare it. For example -

```C#
public void SendToQueueUsingHttp_Int32()
        {
            var connectionString ="Endpoint=sb:// ;SharedAccessKeyName= ;SharedAccessKey= "; // "Your Connection String with manage rights";
            var path = "queuename"; //Name of the Queue
            var protocol = "http"; //Protocol name, currently support http and amqp protocols 
            var qclient = QueueClient.FromConnectionString(connectionString, path, protocol);
            string key = "test";
            int value = 12345;

            Message msg = new Message("Sample message")
            {
                Properties = { { key, value } },
                MessageId = "12345"
            };
            qclient.Send(msg).Wait();

            var rcvMsg = qclient.Receive(ReceiveMode.ReceiveAndDelete).Result;
            Stream strm = rcvMsg.GetBodyStream();
            Assert.True(rcvMsg != null);
            Assert.True(rcvMsg.Properties != null);
            Assert.True(rcvMsg.Properties.ContainsKey(key)); 
            Assert.True(int.Parse((String)rcvMsg.Properties[key]) == value);
            Assert.True(rcvMsg.Properties[key].GetType().Name == "Stirng");
        }
```
### Double with dot(.) 

Every double type should be with dot, for example ```double value = 250.0```

### Int64 with L

64-bit signed integer should be with L, for example ```Int64 value = 225511L```