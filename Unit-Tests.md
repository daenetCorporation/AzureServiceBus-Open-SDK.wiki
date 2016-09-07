## Environment Setup
### How to setup environment for unit test ?
1. Give connection string in ConnectionString property of Program class in ServiceBus.OpenSdk.EnvironmentSetup Console Application and run it.
2. It will create 18 Queue, 15 Topic and 1 Event Hub for each Test because test runs parallelly. Queue name will be iotqueue0, iotqueue2,.....iotqueue18, Topic name will be iottopic0,iottopic1,....iottopic15, Subscription name will be iotsubscription and Event Hub Name will be iotevenhub.
3. Add credentials.json file to ServiceBus.OpenSdk.UnitTestsCore .Net Core Project and add Service Bus Connection Srting under SbConnectionString name. Download credentials.json [here](https://github.com/daenetCorporation/AzureServiceBus-Open-SDK/blob/master/credentials.json).
4. Write ```"copyToOutput": "credentials.json" ``` under buildOptions name in project.json file so, it will be copied automatically to binary (bin\Debug\netcoreapp1.0) folder.

Solution provides several unit test, which test and demonstrate all required messaging operation.

**Test Queue**

   |Name|Description
---|---|---
1.|SendToQueueUsingAmqp_Int32()|Send message to Queue via amqp protocol. It sends an integer property asserts whether the received value is integer.
2.|SendToQueueUsingAmqp_Double()|Send message to Queue via amqp protocol. It sends a double property asserts whether the received value is double.
3.|SendToQueueUsingAmqp_Float()|Send message to Queue via amqp protocol. It sends a float property asserts whether the received value is float.
4.|SendToQueueUsingHttp_Int32()|Send message to Queue via http protocol. It sends an integer property asserts whether the received value is integer.
5.|SendToQueueUsingAmqp_Int64()|Send message to Queue via amqp protocol. It sends an integer64 property asserts whether the received value is integer64.
6.|SendToQueueUsingHttp_Int64()|Send message to Queue via http protocol. It sends an integer64 property asserts whether the received value is integer64.
7.|SendToQueueUsingAmqp_ClsObj()|Send message to Queue via amqp protocol. It sends an integer64 property asserts whether the received value is integer64. Send custom class and asserts if custom class type has same value as it has been sent.
8.|SendToQueueUsingHttp_ClsObj()|Send message to Queue via http protocol. It sends an integer64 property asserts whether the received value is integer64. Send custom class and asserts if custom class has same type as it has been sent.
9.|RcvCompleteFromQueueUsingAmqp()|A loop of messsages will send to Queue via amqp protocol complete the received message loop from Queue. It sends an integer64 property. Assert if the sent message has been received.
10.|RcvAbandonFromQueueUsingAmqp()|Send messsage to Queue via amqp protocol. Abandon the received message from Queue. It sends an integer64 property and message Id. Assert if the sent message has been received and if message id has the same value as it has been sent.
11.|RcvCompleteFromQueueUsingHttp()|Send message to Queue via http protocol. Receive all the messages from Queue and complete them. It sends an integer64 property. Assert if the sent message has been received.
12.|RcvAbandonFromQueueUsingHttp()|Send message to Queue via http protocol. Receive all the messages from Queue and complete them. It sends an integer64 property. Assert if the sent message has been received and if message id has the same value as it has been sent.
13.|SendToQueueUsingHttp_MessageId()|Send message id to Queue via http protocol. It sends an integer property. Assert if the same message is received.
14.|SendToQueueUsingHttp_ReadBody()|Send message to Queue via http protocol. It sends message body and asserts if the body has same value as it has been sent.
15.|SendToQueueUsingAmqp_ReadBody()|Send message to Queue via amqp protocol. It sends message body and asserts if the body has same value as it has been sent.
16.|SendToQueueUsingHttp_ReadCustomBody()|Send message to Queue via http protocol. It sends message custom body and asserts if the custom body has same type as it has been sent.
17.|SendToQueueUsingAmqp_ReadCustomBody()|Send message to Queue via amqp protocol. It sends message custom body and asserts if the custom body has same type as it has been sent.

**Test Topic**

 |Name|Description
---|---|---
1.|SendToTopicUsingHttp_Int32()|Send message to Topic via http protocol. It sends an integer property asserts whether the received value is integer.
2.|SendToTopicUsingHttp_Int64()|Send message to Topic via http protocol. It sends an integer64 property asserts whether the received value is integer64
3.|SendToTopicUsingHttp_Double()|Send message to Topic via http protocol. It sends a double property asserts whether the received value is double.
4.|SendToTopicUsingHttp_Float()|Send message to Topic via http protocol. It sends a float property asserts whether the received value is float.
5.|SendToTopicUsingAmqp_Int32()|Send message to Topic via amqp protocol. It sends an integer property asserts whether the received value is integer.
6.|SendToTopicUsingAmqp_Int64()|Send message to Topic via amqp protocol. It sends an integer64 property asserts whether the received value is integer64.
7.|SendToTopicUsingAmqp_Double()|Send message to Topic via amqp protocol. It sends a double property asserts whether the received value is double.
8.|SendToTopicUsingAmqp_Float()|Send message to Topic via amqp protocol. It sends a float property asserts whether the received value is float.
9.|SendToTopicUsingAmqp_ClsObj()|Send message to topic via amqp protocol. It sends an integer64 property asserts whether the received value is integer64. Send custom class and asserts if custom class type has same value as it has been sent.
10.|SendToTopicUsingHttp_ClsObj()|Send message to topic via http protocol. It sends an integer64 property asserts whether the received value is integer64. Send custom class and asserts if custom class has same type as it has been sent.
11.|RcvAbandonFromSubscriptionUsingAmqp()|Send message to topic via amqp protocol. Abandon the received message from Subscription. It sends an integer64 property and message Id. Assert if the sent message has been received and if message id has the same value as it has been sent.
12.|RcvCompleteFromSubscriptionUsingAmqp()|Send message to topic via amqp protocol. Receive all the messages from subscription and complete them. It sends an integer64 property. Assert if the sent message has been received
13.|RcvAbandonFromSubscriptionUsingHttp()|Send message to topic via http protocol. Receive and complete the message from subscription. It sends an integer64 property. Assert if the same message is received.
14.|RcvCompleteFromSubscriptionUsingHttp()|Send message to topic via http protocol. Receive all the messages from subscription and complete them. It sends an integer64 property. Assert if the sent message has been received.
15.|sendToTopicUsingAmqp_RecvWithThreeSubClients()|Message send to topic via amqp protocol. Receive messages with three subscriptions clients. Assert if all the three subscriptions clients have received the same message as it has been sent.

