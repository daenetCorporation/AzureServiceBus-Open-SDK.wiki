There have some known issues 

###HTTP protocol returns string 
If you want to compare with integer, double or some other type first you have parse it then compare it. for example 
```C#
public void SendToQueueUsingHttp_Int32()
        {
            var connectionString = "Your Connection String with manage rights";
            var path = "Your Queue name";
            var protocol = "Protocol name, for example, amqp or http";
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