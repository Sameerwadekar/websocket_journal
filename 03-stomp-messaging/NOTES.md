# Phase 3: STOMP & Messaging

Status: Completed
Time plan: Days 5-7

## Topics to cover
- [x] What STOMP is and why Spring uses it on top of WebSocket
- [x] `@EnableWebSocketMessageBroker` and `WebSocketMessageBrokerConfigurer`
- [x] Endpoints, application destination prefix (`/app`) and broker prefixes (`/topic`, `/queue`)
- [x] `@MessageMapping` and `@SendTo`
- [x] `SimpMessagingTemplate` to send messages from anywhere in the app
- [x] `/topic` (broadcast) vs `/queue` and `/user` (private)
- [x] SockJS as a fallback

## Things to search
- "spring boot websocket stomp tutorial"
- "simpmessagingtemplate convertAndSendToUser"
- "stomp topic vs queue"
- "messagemapping vs sendto vs sendtouser"
- "what is sockjs and do i need it"

## My notes

### What STOMP is and why Spring uses it
- Raw WebSocket gives us a pipe for raw text or bytes, with no rules for routing, rooms, headers, or message types.
- STOMP (Simple Text Oriented Messaging Protocol) sits on top of WebSocket (like HTTP sits on top of TCP) and gives every message a clear structure: a command (`CONNECT`, `SUBSCRIBE`, `SEND`, `DISCONNECT`), headers (like `destination`, `username`), and a body.
- With STOMP, Spring Boot can route messages to `@Controller` methods using `@MessageMapping` (just like `@RequestMapping` in REST) and push replies to subscribers via a message broker without us manually looping over `Set<WebSocketSession>`.

### Message flow diagram (Client -> /app -> Controller -> Broker -> Subscribers)

Public broadcast flow:

```text
  Client A (index.html)
    |
    | 1. SEND destination:/app/chat.sendMessage
    |    body: {"sender":"sameer","content":"hi","type":"CHAT"}
    v
  Client Inbound Channel (/app prefix matches)
    |
    v
  ChatController (@MessageMapping("/chat.sendMessage"))
    |
    | 2. @SendTo("/topic/public") returns ChatMessage
    v
  Simple Message Broker (/topic)
    |
    +---> Client A (subscribed to /topic/public)
    +---> Client B (subscribed to /topic/public)
    +---> Client C (subscribed to /topic/public)
```

Private user message flow:

```text
  Client A (sender: "alice")
    |
    | 1. SEND destination:/app/chat.privateMessage
    |    body: {"sender":"alice","recipient":"bob","content":"hey","type":"PRIVATE"}
    v
  ChatController (@MessageMapping("/chat.privateMessage"))
    |
    | 2. messagingTemplate.convertAndSendToUser("bob", "/queue/private", chatMessage)
    v
  UserDestinationMessageHandler (resolves /user/bob/queue/private -> bob's session)
    |
    v
  Simple Message Broker (/queue)
    |
    +---> Only Client B ("bob", subscribed to /user/queue/private)
```

### Key STOMP pieces in Spring Boot
- `@EnableWebSocketMessageBroker` + `WebSocketMessageBrokerConfigurer`: Turns on STOMP over WebSocket and Spring's message broker support.
- Handshake endpoint (`/ws`): Configured in `registerStompEndpoints`. This is the single HTTP/WebSocket URL clients initially connect to.
- Application destination prefix (`/app`): Any STOMP `SEND` whose destination starts with `/app` is routed to our `@MessageMapping` controller methods (for example `/app/chat.sendMessage` hits `@MessageMapping("/chat.sendMessage")`).
- Broker prefixes (`/topic`, `/queue`): Handled by `registry.enableSimpleBroker("/topic", "/queue")`. Clients subscribe to these, and Spring's in-memory broker delivers messages to matching subscribers.
  - `/topic/...` is used for pub-sub broadcasts (one message goes to everyone subscribed, like `/topic/public`).
  - `/queue/...` with `/user` prefix (`setUserDestinationPrefix("/user")`) is used for user-specific/private messages. A client subscribes to `/user/queue/private`, and the server sends via `convertAndSendToUser(recipient, "/queue/private", payload)`.
- `@MessageMapping` and `@SendTo`: `@MessageMapping` handles incoming STOMP messages. Adding `@SendTo("/topic/public")` automatically sends the method's return value to that broker destination.
- `SimpMessagingTemplate` (or `SimpMessageSendingOperations`): Lets us send messages programmatically from anywhere in Spring (inside `@MessageMapping` for dynamic routing like private messages, inside `@EventListener`, or from REST controllers/services).
- `ChannelInterceptor`: Intercepts STOMP frames on the inbound channel. In `WebSocketConfig`, on `StompCommand.CONNECT`, we read the native `username` header and call `accessor.setUser(() -> username)` so Spring knows the session's `Principal` name for `convertAndSendToUser`.
- SockJS: A JS/Spring fallback (`withSockJS()`) that tries WebSocket first and falls back to HTTP streaming or long polling if a browser, proxy, or firewall blocks WebSocket.

### Lifecycle events (Join / Leave)
- Spring publishes `SessionConnectEvent` when a STOMP client connects and `SessionDisconnectEvent` when a client disconnects.
- In `WebSocketEventListener`:
  - `SessionConnectEvent` reads `headerAccessor.getUser()` (our Principal username) and broadcasts a `JOIN` message to `/topic/public`.
  - `SessionDisconnectEvent` reads `"username"` from `headerAccessor.getSessionAttributes()` (which was stored earlier in `ChatController.addUser`) and broadcasts a `LEAVE` message to `/topic/public`.

## Step-by-step: What I built (`websocket.zip` + `index.html`)

1. Created Spring Boot app (`com.sameer.websocket`, Java 17, Spring Boot 4.2.0) with `spring-boot-starter-websocket` and `spring-boot-starter-security`.
2. Configured STOMP and user Principal interception in `WebSocketConfig.java`:
   - Registered `/ws` endpoint with allowed origins `http://localhost:3000` and `http://127.0.0.1:3000` and `.withSockJS()`.
   - Enabled simple broker for `/topic` and `/queue`, app prefix `/app`, and user prefix `/user`.
   - Added `ChannelInterceptor` on `configureClientInboundChannel` to read the `username` header from the STOMP `CONNECT` frame and attach it as the session `Principal`.
3. Created `ChatMessage.java` model:
   - Fields: `type` (`CHAT`, `PRIVATE`, `JOIN`, `LEAVE`), `content`, `sender`, `recipient`.
4. Created `ChatController.java`:
   - `@MessageMapping("/chat.sendMessage")` -> `@SendTo("/topic/public")` for group chat.
   - `@MessageMapping("/chat.addUser")` -> stores `username` in WebSocket session attributes and broadcasts `JOIN` to `/topic/public`.
   - `@MessageMapping("/chat.privateMessage")` -> calls `messagingTemplate.convertAndSendToUser(chatMessage.getRecipient(), "/queue/private", chatMessage)`.
   - (Also kept `MessageController.java` with `@MessageMapping("/send")` -> `@SendTo("/topic/messages")` from the first test.)
5. Created `WebSocketEventListener.java`:
   - `@EventListener` for `SessionConnectEvent` and `SessionDisconnectEvent` to broadcast `JOIN` and `LEAVE` notifications to `/topic/public`.
6. Configured `SecurityConfig.java`:
   - Disabled CSRF and Spring Security CORS (letting SockJS handle CORS on `/ws`) and permitted all requests for local development.
7. Built frontend test page `index.html` using `sockjs-client` and `stomp.js`:
   - Connects to `http://localhost:8080/ws` with `{ username: currentUsername }` in the `CONNECT` headers.
   - Subscribes to `/topic/public` and `/user/queue/private`.
   - Sends to `/app/chat.addUser`, `/app/chat.sendMessage`, and `/app/chat.privateMessage`.

## How to test (Step-by-step)

### 1. Start backend and serve `index.html`
1. Run `WebsocketApplication.java` (starts on `http://localhost:8080`).
2. Because `WebSocketConfig.java` allows origins `http://localhost:3000` and `http://127.0.0.1:3000`, serve `03-stomp-messaging/index.html` on port 3000 (for example from the `03-stomp-messaging` folder run `python -m http.server 3000` or `npx serve -l 3000`).
3. Open `http://localhost:3000` in 3 separate browser tabs.

### 2. Test Public Chat, Join/Leave, and Private Messages in the Browser
1. Tab 1: enter username `alice` -> click Connect.
2. Tab 2: enter username `bob` -> click Connect. Tab 1 shows `bob joined!`.
3. Tab 3: enter username `charlie` -> click Connect. Tab 1 and Tab 2 show `charlie joined!`.
4. Public message: in Tab 1 (`alice`), type `hello everyone` under Public Message -> click Send Public. All 3 tabs display `alice: hello everyone`.
5. Private message: in Tab 1 (`alice`), enter recipient `bob` and message `hey bob secret` -> click Send Private.
   - Tab 1 (`alice`) shows `[Private to bob]: hey bob secret`.
   - Tab 2 (`bob`) shows `[Private from alice]: hey bob secret`.
   - Tab 3 (`charlie`) receives nothing.
6. Leave notification: click Disconnect (or close Tab 3 `charlie`). Tab 1 and Tab 2 show `charlie left!`.

### 3. Testing in Postman (STOMP over SockJS Raw WebSocket)
Note: Because `.withSockJS()` is enabled in `WebSocketConfig.java`, connecting Postman directly to `ws://localhost:8080/ws` will fail (SockJS expects `/ws/info` or `/ws/<server-id>/<session-id>/websocket`).

To test with Postman WebSocket:
1. Open Postman -> New -> WebSocket.
2. Use the SockJS raw WebSocket URL format:
   `ws://localhost:8080/ws/000/postman1/websocket`
   (Also make sure `Origin` header matches an allowed origin like `http://localhost:3000` if needed, or temporarily allow `*` in `WebSocketConfig`.)
3. Click Connect. You should receive SockJS open frame `o` (note: SockJS wraps STOMP frames in `["..."]` JSON arrays).
4. Remember every raw STOMP frame must end with a null character (`\u0000`) and inside SockJS raw transport it is sent as a JSON string array `["FRAME\n\n\u0000"]`. Because typing null bytes and SockJS escaping by hand in Postman is clunky, `index.html` with `sockjs-client` + `stomp.js` is much faster for daily testing.
5. If testing a plain STOMP endpoint (without `.withSockJS()`) in Postman, the raw STOMP frames to send are:

   Frame 1 (Connect with username header):
   ```text
   CONNECT
   accept-version:1.2
   username:alice

   ^@
   ```
   (Where `^@` represents the `\0` null byte.)

   Frame 2 (Subscribe to public and private destinations):
   ```text
   SUBSCRIBE
   id:sub-0
   destination:/topic/public

   ^@
   ```
   ```text
   SUBSCRIBE
   id:sub-1
   destination:/user/queue/private

   ^@
   ```

   Frame 3 (Send public message to `/app/chat.sendMessage`):
   ```text
   SEND
   destination:/app/chat.sendMessage
   content-type:application/json

   {"sender":"alice","content":"hello from postman","type":"CHAT"}^@
   ```

   Frame 4 (Send private message to `/app/chat.privateMessage`):
   ```text
   SEND
   destination:/app/chat.privateMessage
   content-type:application/json

   {"sender":"alice","recipient":"bob","content":"secret msg","type":"PRIVATE"}^@
   ```

## Things that confused me / took time to click
- `/app` vs `/topic` vs `/user/queue`:
  - Clients send TO `/app/...`, never directly to `/topic/...` (if you want controller validation/logic to run).
  - Clients subscribe TO `/topic/public` and `/user/queue/private`.
  - On the server, `convertAndSendToUser("bob", "/queue/private", msg)` does NOT have `/user` in the second argument—Spring prepends `/user/{username}` automatically because `setUserDestinationPrefix("/user")` is set.
- Why `ChannelInterceptor` was needed for private messages: without Spring Security login, `headerAccessor.getUser()` is null, so `convertAndSendToUser` has no idea which WebSocket session belongs to `"bob"`. Reading `username` from the STOMP `CONNECT` header and calling `accessor.setUser(...)` solves this for learning/testing.
- CORS + SockJS gotcha: `WebSocketConfig` only allows `http://localhost:3000` and `http://127.0.0.1:3000`. Opening `index.html` directly via `file://` or Live Server port `5500` gets blocked by CORS on `/ws/info` unless that origin is allowed too.
- Double JOIN notice: right now both `WebSocketEventListener` (`SessionConnectEvent`) and `ChatController.addUser` (`/app/chat.addUser`) send a `JOIN` message to `/topic/public`. Also, `SessionConnectEvent` fires before the client finishes subscribing to `/topic/public`, whereas `/app/chat.addUser` runs after subscribing and stores `"username"` in `sessionAttributes` (which `SessionDisconnectEvent` needs later for the `LEAVE` message).

## Small practice project
Goal: A public group chat room.

1. Configure STOMP with a `/ws` endpoint, `/app` prefix and `/topic` broker
2. Create a `@MessageMapping("/chat.send")` method that broadcasts to `/topic/public`
3. Test it with a simple HTML page using stomp.js
4. Add a join/leave notification when users connect or disconnect (listen to `SessionConnectEvent` and `SessionDisconnectEvent`)
5. Then add a private message: send to one user only with `convertAndSendToUser`

## Practice log
- [x] STOMP configured and connecting
- [x] Public chat working across 3 browser tabs
- [x] Join/leave events working
- [x] Private message to a single user working
- [x] Drew the message flow diagram and committed it
