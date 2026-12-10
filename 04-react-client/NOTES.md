# Phase 4: React Client

**Status:** Not started
**Dates:** 
**Time plan:** Week 2

## Topics to cover
- [ ] Native `WebSocket` API vs `@stomp/stompjs`
- [ ] Connect, subscribe, publish and disconnect
- [ ] Managing the connection inside `useEffect` with proper cleanup (no duplicate connections)
- [ ] Automatic reconnect and connection status (connecting, connected, disconnected)
- [ ] Storing live messages in state without re-render problems
- [ ] A reusable custom hook (for example `useWebSocket`)

## Things to search
- "react stomp client spring boot"
- "react websocket hook useEffect cleanup"
- "@stomp/stompjs reconnect delay"
- "react websocket strict mode double connection"
- "react custom hook websocket"

## My notes
_(write in your own words)_

-

## Things that confused me / took time to click
-

## Small practice project
**Goal:** A real chat UI connected to your Phase 3 backend.

1. Create a React app with a message list, input box and send button
2. Connect with `@stomp/stompjs` inside a `useEffect`, and disconnect on cleanup
3. Show a connection status indicator (green / red)
4. Auto-scroll to the newest message
5. Move the connection logic into a `useWebSocket` custom hook
6. Test what happens when you stop the backend, then start it again (does it reconnect?)

## Practice log
- [ ] React connected and receiving messages
- [ ] Sending messages from the UI
- [ ] Connection status indicator
- [ ] Auto-reconnect verified
- [ ] No duplicate connections under React StrictMode
- [ ] Custom hook extracted
