![systems-diagram](https://github.com/triplea-game/triplea/assets/12397753/934c01a1-9490-46a6-bb80-b169ab8ffe16)

### Request Routing

All requests are sent to the same "prod.triplea-game.org" URL where NGINX forwards the request to its final destination by looking at the context-path of the request and the game version sent in HTTP header.

This design allows for us to have multiple servers & multiple versions of any given server while keeping the same hostname used by the client.


