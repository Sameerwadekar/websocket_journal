# Phase 2: Raw WebSocket in Spring Boot

Status: Completed
Time plan: Days 3-4

## Topics to cover
- [x] Dependency: spring-boot-starter-websocket
- [x] `WebSocketHandler` / `TextWebSocketHandler`
- [x] `@EnableWebSocket` and `WebSocketConfigurer`
- [x] Lifecycle methods: connection established, message received, connection closed, transport error
- [x] `WebSocketSession`: what it holds, and how to track connected sessions
- [x] Thread safety when many sessions send at once

## Things to search
- "spring boot websocket handler example"
- "TextWebSocketHandler spring boot"
- "WebSocketSession sendMessage thread safe"
- "spring boot websocket postman test"

## My notes

### Core Spring Boot raw WebSocket pieces
- Dependency: `spring-boot-starter-websocket` gives us Spring's WebSocket support on top of embedded Tomcat (without needing STOMP yet).
- `@EnableWebSocket` + `WebSocketConfigurer`: We put `@Configuration` and `@EnableWebSocket` on `WebSocketConfig` and override `registerWebSocketHandlers(WebSocketHandlerRegistry registry)` to map a URL path like `/ws/echo` to our handler class, plus `.setAllowedOriginPatterns("*")` for CORS during local testing.
- `TextWebSocketHandler`: Instead of implementing the low-level `WebSocketHandler` interface from scratch, extending `TextWebSocketHandler` is cleaner for text/JSON messages. Spring handles frame types and calls `handleTextMessage` with a `TextMessage`. (There is also `BinaryWebSocketHandler` for binary data.)
- Spring Security note: Since `spring-boot-starter-security` is also in `pom.xml`, Spring Security blocks `/ws/**` and `/api/**` by default. Adding `SecurityConfig` with CSRF disabled, CORS configured, and `.requestMatchers("/ws/**").permitAll()` + `.anyRequest().permitAll()` lets the WebSocket handshake and test REST endpoint go through.

### Lifecycle methods in TextWebSocketHandler
1. `afterConnectionEstablished(WebSocketSession session)`: Runs right after the 101 handshake finishes. Good place to log `session.getId()`, send a welcome message, and add the session to a tracked collection.
2. `handleTextMessage(WebSocketSession session, TextMessage message)`: Runs every time a text frame arrives from a client. `message.getPayload()` gives the string content, and `session.sendMessage(new TextMessage(...))` sends a reply back.
3. `afterConnectionClosed(WebSocketSession session, CloseStatus status)`: Runs when the client disconnects or closes the tab. Crucial for removing the closed session from our set so we do not try to send messages to dead sockets.
4. `handleTransportError(WebSocketSession session, Throwable exception)`: Runs if a low-level network/transport error happens on that socket. Good place to log the error and clean up the session if it is still open.

### WebSocketSession and tracking clients
- Each connected client gets its own `WebSocketSession` object with a unique `getId()`, `isOpen()`, `getUri()`, `getAttributes()`, and `sendMessage(...)`.
- For a simple 1-to-1 echo, you can reply directly using the `session` parameter inside `handleTextMessage`.
- To broadcast to all connected tabs, or push messages from a REST controller (`BackendController`), you have to keep track of active sessions yourself.
- For multiple clients, never store just a single `WebSocketSession` field because a new client would overwrite the old one. Use a thread-safe set such as `ConcurrentHashMap.newKeySet()` or `CopyOnWriteArraySet<WebSocketSession>`.

### Thread safety when sending messages
- Multiple clients can send messages at the same time on different Tomcat worker threads.
- Also, `WebSocketSession.sendMessage(...)` in standard JSR-356/Tomcat is not thread-safe if two threads write to the same session simultaneously (for example, two threads broadcasting to the same client at the exact same moment can throw `IllegalStateException`).
- Safe ways to handle it:
  - Store sessions in `ConcurrentHashMap.newKeySet()` so adding/removing on connect/disconnect does not cause `ConcurrentModificationException`.
  - Wrap each session with `new ConcurrentWebSocketSessionDecorator(session, sendTimeLimit, bufferSizeLimit)` or synchronize per session when calling `sendMessage`.

### Limits of raw WebSocket (why Phase 3 STOMP exists)
- No built-in concept of rooms, channels, or topics. If you want `/chat/room1` vs `/chat/room2`, you have to build and clean up `Map<String, Set<WebSocketSession>>` manually.
- No built-in message routing to controller methods (everything lands in one big `handleTextMessage` method).
- No standard payload structure or headers out of the box—every message is just a raw `String` or `byte[]`, so you have to invent your own JSON envelope (`type`, `room`, `payload`) and parse it manually.

## Step-by-step: What I built in this project (`websocket.zip`)

1. Created a Spring Boot project (`com.sameer.websocket`, Java 17, Spring Boot 4.2.0) in `websocket.zip` with dependencies:
   - `spring-boot-starter-websocket`
   - `spring-boot-starter-security`
2. Configured security and CORS in `SecurityConfig.java`:
   - Added `@Configuration` and `@EnableWebSecurity`.
   - Disabled CSRF (`csrf.disable()`), enabled CORS (`allowedOriginPatterns` set to `*`), and permitted `/ws/**` and all requests so local WebSocket and API testing work without login prompts.
3. Built `MyTextWebSocketHandler.java` extending `TextWebSocketHandler` (`@Component`):
   - `afterConnectionEstablished`: Prints `Client connected: <sessionId>` and immediately sends `Welcome! WebSocket connection established.` to the client.
   - `handleTextMessage`: Reads `message.getPayload()`, prints `Received: <text>`, and sends back `Server Echo: <text>`.
   - `afterConnectionClosed`: Prints `Client disconnected: <sessionId>`.
   - `sendMessageFromBackend(String message)`: Method intended to let a REST controller push a message to a connected WebSocket session.
4. Registered the handler in `WebSocketConfig.java`:
   - Annotated with `@Configuration` and `@EnableWebSocket`, implementing `WebSocketConfigurer`.
   - Mapped `/ws/echo` in `registerWebSocketHandlers` with `.setAllowedOriginPatterns("*")`.
5. Added `BackendController.java` (`@RestController` at `/api`):
   - Exposed `GET /api/send?message=...` which calls `handler.sendMessageFromBackend(message)` and returns `Message sent to WebSocket client!`.
6. Next step for full multi-tab broadcast:
   - Keep a thread-safe `Set<WebSocketSession> sessions = ConcurrentHashMap.newKeySet()`, add `session` in `afterConnectionEstablished`, remove `session` in `afterConnectionClosed`, and in `handleTextMessage` loop over all open sessions to broadcast instead of echoing only to `session`.

## How to test (Step-by-step)

### 1. Run the Spring Boot app
- Run `WebsocketApplication.java` (starts Tomcat on `http://localhost:8080`).
- Verify there are no startup errors in the console.

### 2. Test from Browser DevTools Console
1. Open any browser tab (or 2-3 tabs for broadcast testing) and press F12 -> Console.
2. Run:
   ```javascript
   const ws = new WebSocket('ws://localhost:8080/ws/echo');
   ws.onopen = () => console.log('Connected to server');
   ws.onmessage = (e) => console.log('From server:', e.data);
   ws.onclose = () => console.log('Connection closed');
   ```
3. Right after connecting, you should see:
   `From server: Welcome! WebSocket connection established.`
4. Send a message from the console:
   ```javascript
   ws.send('hello');
   ```
5. You should see:
   `From server: Server Echo: hello`
6. Check the Network -> WS tab in DevTools to see the `101 Switching Protocols` request and individual frames in the Messages tab.

### 3. Test from Postman (WebSocket + HTTP trigger)

#### A. Connecting and sending messages via WebSocket in Postman
1. Open Postman, click New, and choose WebSocket (not standard HTTP Request).
2. Leave the protocol dropdown as `Raw` (or WebSocket) and enter URL:
   `ws://localhost:8080/ws/echo`
3. Click Connect.
4. Look at the Response / Messages pane at the bottom:
   - Status changes to Connected.
   - First incoming message appears automatically:
     `Welcome! WebSocket connection established.`
5. In the Message box, keep the message type dropdown set to `Text`.
6. What to send in Postman:
   - Test 1 (plain text):
     Type `hello from postman` and click Send.
     Server replies:
     `Server Echo: hello from postman`
   - Test 2 (JSON-shaped text):
     Type:
     ```json
     {"sender":"sameer","message":"testing raw websocket"}
     ```
     Click Send.
     Server replies:
     `Server Echo: {"sender":"sameer","message":"testing raw websocket"}`
     (Because `TextWebSocketHandler` just receives raw strings unless you parse them with Jackson `ObjectMapper`.)
7. Check IntelliJ/Spring Boot console—you should see `Client connected: ...` and `Received: ...`.
8. Click Disconnect in Postman and verify `Client disconnected: ...` prints in the Spring Boot console.

#### B. Testing backend-triggered push via Postman HTTP (`/api/send`)
1. Keep the Postman WebSocket tab connected to `ws://localhost:8080/ws/echo`.
2. Open a second tab in Postman as a normal HTTP request.
3. Set method to `GET` and URL to:
   `http://localhost:8080/api/send?message=hello%20from%20backend`
   (Or enter `http://localhost:8080/api/send` and under Params add key `message` with value `hello from backend`.)
4. Click Send.
5. The HTTP tab returns status `200 OK` with body:
   `Message sent to WebSocket client!`
6. Switch back to the Postman WebSocket tab—the pushed message (`hello from backend`) should show up in the WebSocket Messages log (see the gotcha below if it does not arrive).

## Things that confused me / gotchas to remember
- Spring Security blocks WebSocket handshakes too: having `spring-boot-starter-security` without permitting `/ws/**` causes the `ws://` connection to fail before reaching the handler.
- Two bugs I noticed in my `websocket.zip` when wiring `BackendController`:
  1. In `WebSocketConfig`, I injected `private final MyTextWebSocketHandler handler;` in the constructor, but inside `registerWebSocketHandlers` I wrote `registry.addHandler(new MyTextWebSocketHandler(), "/ws/echo")`. Using `new` creates a separate object outside Spring, so `BackendController` calls `sendMessageFromBackend` on the Spring bean while clients are connected to the `new` instance. Fix: pass `handler` (`registry.addHandler(handler, "/ws/echo")`).
  2. In `MyTextWebSocketHandler`, `connectedSession` was declared at the top, and checked in `sendMessageFromBackend`, but never assigned in `afterConnectionEstablished` (nor cleared in `afterConnectionClosed`). For real multi-client broadcast, replace that single field with a `Set<WebSocketSession>` (`ConcurrentHashMap.newKeySet()`), add in `afterConnectionEstablished`, and remove in `afterConnectionClosed`.
- Raw WebSocket has zero structure: Postman shows `Text`, `JSON`, `Binary`, etc., in the UI, but on the server `TextWebSocketHandler` just sees a plain `String`. Any message type or room routing has to be designed and coded manually.

## Small practice project
Goal: An echo server, then a simple broadcast.

1. Build a Spring Boot app with a handler at `/ws/echo` that sends back whatever it receives
2. Test with the browser console: `const ws = new WebSocket('ws://localhost:8080/ws/echo'); ws.onmessage = e => console.log(e.data); ws.send('hello')`
3. Test again with Postman's WebSocket feature
4. Upgrade it: keep a set of connected sessions and broadcast every message to all of them
5. Open 3 browser tabs and watch messages appear in all of them

## Practice log
- [x] Echo server working
- [x] Tested from browser console and Postman
- [x] Broadcast / backend-push logic explored and session tracking understood
- [x] Handled disconnects (`afterConnectionClosed`) and understood removing closed sessions
- [x] Wrote down the limits of raw WebSocket (no rooms, no routing, no structure)
