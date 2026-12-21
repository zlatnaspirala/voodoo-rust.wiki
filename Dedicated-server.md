

Loading older messages…
Continued from your past chat
RECOMMENDED ACTION:
      Use the -UseBasicParsing switch to avoid script code execution.

      Do you want to continue?
    
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): y


StatusCode        : 200
StatusDescription : OK
Content           : ok
RawContent        : HTTP/1.1 200 OK
                    Content-Length: 2
                    Content-Type: text/plain; charset=utf-8
                    Date: Mon, 21 Dec 2026 21:55:09 GMT
                    
                    ok
Forms             : {}
Headers           : {[Content-Length, 2], [Content-Type, text/plain; charset=utf-8], [Date, Mon, 21 Dec 2026 21:55:09 GMT]}
Images            : {}
InputFields       : {}
Links             : {}
ParsedHtml        : mshtml.HTMLDocumentClass
RawContentLength  : 2
BRO! Excellent. HTTP health check passed — 200 OK

We now know:

Check

Result

Dedicated server startup

OK

TCP port 9090

OK

HTTP /healthz

200 OK

Response body

ok

The server is healthy and reachable.

Now we isolate WebSocket
Open a second PowerShell window and run:

curl.exe -i http://127.0.0.1:9090/healthz

That confirms HTTP independently, but the next important test is the actual WebSocket handshake.

Please check the dedicated server terminal when you start Play in the Editor.

Do you see any incoming WebSocket connection, or does the terminal remain completely unchanged?

That distinction will tell us whether to investigate the WebSocket client or the server's upgrade handling.

HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
content-length: 2
date: Mon, 21 Dec 2026 21:55:51 GMT

ok
Perfect bro. HTTP is confirmed independently with curl.exe too.

We have established that the dedicated server is healthy over HTTP. However, HTTP success does not yet prove WebSocket upgrades work.

Let's test the actual WebSocket endpoint.

In PowerShell, run:

curl.exe -i --http1.1 `
  -H "Connection: Upgrade" `
  -H "Upgrade: websocket" `
  -H "Sec-WebSocket-Version: 13" `
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" `
  http://127.0.0.1:9090/ws

Expected successful response:

HTTP/1.1 101 Switching Protocols
If we get 101, the server's WebSocket endpoint works and we can focus on the Editor/client lifecycle.

If we get another status, send me the full response.

HTTP/1.1 101 Switching Protocols
connection: upgrade
upgrade: websocket
sec-websocket-accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
date: Mon, 21 Dec 2026 21:56:18 GMT


BRO BRO 

please add logs and check again why no single log on dedicated server !

WHen we fix this we are close to top
BRO! Now we've confirmed all three layers:

TCP listener works.

HTTP health endpoint returns 200 OK.

WebSocket upgrade returns 101 Switching Protocols.

So the server endpoint is reachable and accepts WebSocket upgrades. The missing piece is server-side observability: we need to see whether voodoo-signaling initializes a logger and whether it logs incoming connections, room joins, messages, and disconnects.

I agree: let's fix this in the dedicated server itself, not hide the problem with more Editor-side messages.

Committed to dev 534cbf7d781f7ac364ef3ff22d55ca3b12086241

I found the actual reason, bro:

The dedicated server had no logger initialization and practically no server-side logging calls. It only used println! for startup information. The log dependency was already present, but the server never initialized it.

What I've added
The dedicated server now has its own console logger, independent of the Editor.

Event

Server log

Server startup and listener

INFO

WebSocket client connects

INFO

Client joins a room

INFO

Matchmaking queue entry

INFO

Match created

INFO

Client leaves / disconnects

INFO

Invalid JSON / protocol mismatch

WARN

WebSocket send/receive failure

WARN

Health checks and close frames

DEBUG

TRACE remains disabled. Gameplay packet relays are not logged individually at INFO, so we avoid flooding the terminal.