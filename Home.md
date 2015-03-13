Welcome to the social-game wiki!

Microservices: 
- authentication & credentials (to study) 
- users + groups -> db Cassandra 
- pulling/streaming MS for each social platform -> write them into Kafka 
- analyzers (read events from Kafka with Spark) and publish results in Kafka 
- notifier reads results and notify users 

Communicate with REST interface: 
- Spray/Akka as main frontend framework 
- Play for Websocket 

Use case: 
1. 
1. user create main account 
2. give credentials to access twitter feed, google+ messages, medium, github, etc. 
3. users are notified (think how) for its achievements 

Libraries: 
- Reactive Kafka: https://github.com/softwaremill/reactive-kafka
- Phantom: https://github.com/websudos/phantom