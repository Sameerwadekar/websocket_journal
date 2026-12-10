# Phase 7: Real Project

**Status:** Not started
**Dates:** 

## Project being built
Add a real-time feature to a project I already have.

- Project repo:

## Feature idea (pick one)
- [ ] Live order status updates (customer sees "preparing, out for delivery" instantly)
- [ ] Admin notification feed (new order, new signup)
- [ ] One-to-one chat with online/offline status and "typing..." indicator
- [ ] Other:

## Architecture
- WebSocket / STOMP: live delivery
- MongoDB: chat or notification history (a natural fit for message data)
- MySQL: users, orders and other relational data
- Redis or RabbitMQ: relay between instances
- Docker Compose: running everything together

## What I did
- [ ] Added the real-time feature end to end (React to Spring Boot)
- [ ] JWT-secured connections
- [ ] Message history saved and loaded on page open
- [ ] Docker Compose with all services
- [ ] Tested with 2 backend instances
- [ ] README with architecture diagram and run instructions

## My notes
_(what worked, what broke, how I debugged it)_

-

## Interview talking points
1. What problem the feature solves and why WebSocket instead of polling
2. How I authenticated connections
3. How I scaled it across instances
4. What I'd improve next

## LinkedIn post
- [ ] Posted about it, link:
