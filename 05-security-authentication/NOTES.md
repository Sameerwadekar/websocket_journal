# Phase 5: Security & Authentication

**Status:** Not started
**Dates:** 
**Time plan:** Week 2

## Topics to cover
- [ ] Why browsers can't set custom headers on the native WebSocket handshake
- [ ] Sending a JWT: query parameter vs STOMP CONNECT header (and the trade-offs of each)
- [ ] `ChannelInterceptor` to validate the token on CONNECT
- [ ] Setting the authenticated `Principal` so `/user` destinations work
- [ ] Restricting who can subscribe to what
- [ ] Allowed origins (CORS for WebSocket)
- [ ] `wss://` in production

## Things to search
- "spring security websocket jwt authentication"
- "stomp channelinterceptor jwt"
- "websocket cors allowed origins spring"
- "websocket jwt query parameter security risk"
- "spring websocket principal convertAndSendToUser"

## My notes
_(write in your own words)_

-

## Things that confused me / took time to click
-

## Small practice project
**Goal:** Only logged-in users can connect, and private messages reach only the right user.

1. Add JWT login to your Spring Boot app (or reuse an existing one)
2. Send the token in the STOMP CONNECT headers from React
3. Validate it in a `ChannelInterceptor`, reject the connection if invalid
4. Set the `Principal` from the token so `convertAndSendToUser(username, ...)` works
5. Test: connect without a token (should fail), with a valid token (works), and send a private message between two users
6. Restrict `allowedOrigins` to your frontend URL only

## Practice log
- [ ] Unauthenticated connections rejected
- [ ] JWT validated on CONNECT
- [ ] Private messages reach only the intended user
- [ ] allowedOrigins locked down
- [ ] Wrote down why putting the token in the URL is risky
