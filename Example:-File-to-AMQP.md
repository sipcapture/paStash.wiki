## AMQP
PaStash natively support [AMQP exchange](https://www.rabbitmq.com/tutorials/amqp-concepts.html) such as [RabbitMQ](http://www.rabbitmq.com/) _(required)_ for distribution and queuing of data and messages.

#### Log Agent(s)
Send messages with topic ```test``` on exchange ```pastash```
```
input {
  file {
    path => "/var/log/nginx/access.log"
  }
}

output {
  amqp {
    host => log_server
    port => 5672
    exchange_name => pastash
    topic => test
  }
}
```


#### Log Server
Receive messages from topic ```test``` on exchange ```pastash```
```
input {
  amqp {
    host => localhost
    port => 5672
    exchange_name => pastash
    topic => test
  }
}

output {
  stdout {}
}
```