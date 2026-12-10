# Phase 6: Scaling WebSockets

**Status:** Not started
**Dates:** 
**Time plan:** Week 3

Links to the system design journal (scaling, messaging and the chat / notification designs).

## Topics to cover
- [ ] Why WebSockets are hard to scale (connections are stateful and live on one server)
- [ ] Why the in-memory broker breaks with 2+ servers
- [ ] External broker relay: RabbitMQ (STOMP broker relay) or Redis Pub/Sub
- [ ] Load balancing WebSockets (nginx upgrade headers, sticky sessions)
- [ ] Heartbeats (ping/pong) and detecting dead connections
- [ ] Reconnection strategy and backoff
- [ ] How many connections one server can hold (rough idea)

## Things to search
- "scaling websockets spring boot redis"
- "websocket load balancer sticky session"
- "spring stomp rabbitmq broker relay"
- "nginx websocket proxy upgrade header"
- "websocket heartbeat ping pong"
- "design chat application system design"

## My notes
_(write in your own words)_

-

## Things that confused me / took time to click
-

## Small practice project
**Goal:** Prove a message crosses servers.

1. Run 2 instances of your Spring Boot chat app with Docker Compose
2. Put nginx in front with the WebSocket upgrade headers
3. First, with the in-memory broker: connect user A to instance 1 and user B to instance 2, send a message, and confirm it does NOT arrive (this is the problem)
4. Fix it with Redis Pub/Sub or a RabbitMQ broker relay
5. Repeat the test and confirm the message now arrives
6. Write the before and after in your notes with a diagram

## Practice log
- [ ] 2 instances behind nginx
- [ ] Reproduced the cross-server problem
- [ ] Fixed with Redis or RabbitMQ
- [ ] Verified a message reaches a user on the other instance
- [ ] Explained "how would you scale a chat app" in my own words
