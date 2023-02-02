# 1) RabbitMQ 설치
## Docker로 설치
`docker run -d --hostname local-rabbit --name rabbit-3.10.17-management -p 5672:5672 -p 15672:15672 rabbitmq:3.10.17-management`


## management UI로 접속
- http://localhost:15672/
  - guest/guest
- spring-boot에서 사용할 사용할 계정 추가가 필요하다.

# 2) spring-boot 설정
## build.gradle
`implementation 'org.springframework.boot:spring-boot-starter-amqp'`

## application.yaml 설정
- spring.rabbitmq.host
- spring.rabbitmq.port
- spring.rabbitmq.username
- spring.rabbitmq.password

## Configuration 설정: RabbitMQConfig 참조
- ConnectionFactory
- MessageConverter: Jackson2JsonMessageConverter
- SimpleRabbitListenerContainerFactory

## Receiver(RabbitListener) 등록
`@RabbitListener(bindings = {@QueueBinding(value = @Queue(name = HelloQueueConst.QUEUE_NAME), exchange = @Exchange(name=HelloQueueConst.WORLD_EXCHANGE))})`