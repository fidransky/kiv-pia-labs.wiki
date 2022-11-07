**TOTD:**

- learn about messaging and application events
- pass message from application to message broker and back
- finish streaming WS API implementation

## Terms and theory

### Messaging

Generally, messaging is a programming technique allowing us to add indirection to our source code. Instead of making _service A_ call _service B_ directly, we can make _service A_ produce messages and _service B_ consume messages. The part sitting in between, actually handling message delivery is called a message broker (aka message queue, MQ).

This is publish-subscribe messaging model in practice. Effectively, there may be many modules producing messages and many modules consuming them - which is not always desirable. Most message brokers provide two message delivery strategies:

1. **topic** - each produced message is delivered to **all** subscribed consumers (possibly multiple times)
2. **queue** - each produced message is delivered to **one** subscribed consumer (possibly multiple times)

The strategy determines the destination that messages are published to and consumed from. Additionally to consuming messages sent to a pre-determined destination, message brokers also allow consumers to specify destinations with wildcards. See [ActiveMQ documentation](https://activemq.apache.org/wildcards.html) for examples.

#### Protocol

Message brokers use protocols for communication with its clients (publishers, subscribers) and there's many of them available (MQTT, STOMP, OpenWire, ...). Fortunately, message brokers usually support all of them and allow us to mix and match protocols used by all parties - use MQTT for publishers, STOMP for subscribers and leave it up to the message broker to handle the differences.

### Application events

Similarly to messaging in inter-service communication, most frameworks come with some support of application events allowing us to enjoy the same benefits within a single service (= application).

In Spring, we use `ApplicationEventPublisher` interface to publish events. On the other end, we use `@EventListener` annotation to listen for events.

While this technique surely helps to reduce code coupling, it doesn't scale. Since the events are only delivered in given application, they never reach past it. If there's multiple replicas of the same service, they can't access each other's events. You still need an external message broker for that.

## Practice

### 1. Publish an event when a new message is sent

Create a new `MessageSentEvent` class as a wrapper of a new `Message` sent to a `Room`.

Use DI to autowire `ApplicationEventPublisher` to `RoomService`.

Extend the `RoomService.sendMessageToRoom` method to use `ApplicationEventPublisher` to publish the `MessageSentEvent` when a message is successfully sent.

### 2. Listen for the event

Create a new `@Service` class with a single method accepting `MessageSentEvent` as its only parameter. The name of the class and the method is not important.

Make the method log message's text.

Make the method listen for `MessageSentEvent` application events using `@EventListener` annotation.

### 3. Forward the sent message to message broker

#### 3.1 Start and explore ActiveMQ

Start Apache ActiveMQ message broker using Docker:

```sh
docker run -it --rm --name activemq -p 61614:61614 -p 61616:61616 -p 8161:8161 rmohr/activemq
```

Note the port mappings:

- port 8161 serves broker management UI
- port 61614 allows WebSocket connections
- port 61616 allows JMS connections

Go to http://localhost:8161 and explore the broker management UI.

#### 3.2 Configure JMS

Add `org.springframework:spring-jms` and `org.apache.activemq:activemq-pool` dependencies to _pia-labs-core_ submodule.

Create a new `@Configuration` class and annotate it with `@EnableJms` annotation to enable Spring JMS.

Define a new `ActiveMQConnectionFactory` bean using `localhost:61616` (JMS) as broker URL.

Define a new `PooledConnectionFactory` bean, serving as a JMS connection pool.

Define a new `JmsTemplate` bean using JMS connection factory, setting it to use pub-sub (topic) messaging strategy.

#### 3.3 Send message using `JmsTemplate`

Extend your class with `@EventListener` method to autowire `JmsTemplate` bean.

Use `JmsTemplate.convertAndSend` method to forward the sent message to the message broker with destination set to `kiv.pia.chat.room.{roomId}` (replace the `roomId` with actual value).

Now, `JmsTemplate` fails to send the message because it cannot be serialized. To fix it, let's serialize the message to JSON first.

#### 3.4 Configure `MessageConverter`

Move `ObjectMapper` bean definition from _pia-labs-web_ submodule to _pia-labs-core_.

Define a new `MessageConverter` bean, using its `MappingJackson2MessageConverter` implementation backed by `ObjectMapper`.

Make the previously defined `JmsTemplate` bean use the new `MessageConverter`.

#### 3.5 Try that it works

With the message broker running in Docker, open its management UI at http://localhost:8161.

Start your app as usual and send some messages to a chat room.

Go to http://localhost:8161/admin/topics.jsp and check that some topics were created and there are some messages enqueued.

### 4. Consume messages and pass them to streaming WS API

#### 4.1 Add WebSocket support for GraphQL WS API

Add `org.springframework:spring-websocket` and `org.apache.tomcat.embed:tomcat-embed-websocket` dependencies to _pia-labs-web_ submodule.

Extend `GraphQLConfig` class (create [during lab 05](https://github.com/fidransky/kiv-pia-labs/wiki/WS-API---GraphQL#4-configure-spring-for-graphql)) to support subscriptions using WebSocket (see [commit c064d36](https://github.com/fidransky/kiv-pia-labs/commit/c064d36934ba9bbe78e057c652c817519970e5ef)).

#### 4.2 Extend core to support message streaming

Add `messageSink` property to the `Room` domain class. This is a Reactive data type serving as both message sink and message emitter:

```java
private final Sinks.Many<Message> messageSink = Sinks.many().multicast().onBackpressureBuffer();
```

Add a new `streamMessages` method to the `Room` domain class returning the `messageSink`.

Add a new `streamRoomMessages` method to the `RoomService` class. Implement it similarly to the `getRoomMessages` method but call the newly created `Room.streamMessages` method instead.

#### 4.3 Update WS API endpoints to actual stream messages

Update `streamRoomMessages` method (annotated with `@SubscriptionMapping`) in `GraphQLController` to use the newly implemented `RoomService.streamRoomMessages` method.

Update `streamRoomMessages` method in `MessageController` to use the newly implemented `RoomService.streamRoomMessages` method.

#### 4.4 Try that it works

With both the message broker and the application running, open GraphiQL at http://localhost:8080/pia-labs/spring/graphiql.

Run following GraphQL query with `roomId` variable set to ID of your choice:

```
subscription streamRoomMessages($roomId: ID!) {
  streamRoomMessages(roomId: $roomId) {
    id
    text
  }
}
```

### 5. Check examples on how to use messaging in UI

Examples:

- [commit 3b43695](https://github.com/fidransky/kiv-pia-labs/commit/3b436953700aada513c36ae5e5f7ab8a92e6b894) - client-side UI streaming messages from message broker using STOMP via WebSocket
- [commit 19fad94](https://github.com/fidransky/kiv-pia-labs/commit/19fad94d0f2921431236cc7e8fab78c351f2a76b) - server-side UI streaming messages from message broker using STOMP via WebSocket
- [commit 68750d9](https://github.com/fidransky/kiv-pia-labs/commit/68750d9ba01df59a3b93fd61588315692f51d556) - client-side UI streaming messages from REST WS API using [SSE (server-sent events)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)

## Sources

- https://hub.docker.com/r/rmohr/activemq
- https://stomp-js.github.io/guide/stompjs/using-stompjs-v5.html
- https://activemq.apache.org/wildcards
- https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jms/annotation/JmsListener.html
