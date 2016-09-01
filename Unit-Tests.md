Solution provides several unit test, which test and demonstrate all required messaging operation.


	|Name	|Description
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

