### Known issues
There have some known issues 

1. HTTP protocol returns string : If you want to compare with integer, double or some other type first you have parse it then compare it. for example 
```C#
public void SendToQueueUsingHttp_Int32()
        {
            var qclient = getQueueClient(Settings.Queue3, "http");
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
