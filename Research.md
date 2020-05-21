The research part of the wiki. this can be any notes of any kind for the project.

## websockets
Since the games are designed around many clients connected to the system, and receiving data from the server for that specific game, we need to solve the session affinity problem.

This is to say that if the games are being handled by a single instance, we are able to communicate and broadcast data to clients about a game all in memory. When we now say we can have 3 separate instances, we have a problem that the game on one instance then requires the players of that game to connect to that same instance. 

In most cloud provided systems, this is not something that is done. 

So we can solve this in several ways, but here are some notes on the subject.

### dedicated WebSocket server/router
Google back in the day did this by having the WebSocket server on managed compute servers https://cloud.google.com/solutions/real-time-gaming-with-node-js-websocket#using_compute_engine_for_websocket_server. This seems to be OK but I would like to avoid managing instances to ensure cost is fully flexible. 

This would also mean that our application code would need to include the notion of what server or URL to return for a game. This does not seem ideal for the use case.

### database
Another approach is to share state in a data store other than memory. This seems like the right approach. Some thoughts around this are mostly that of performance and cost. In the case of the game, the tolerance of latency is low, I think since part of the game is guessing before others. Timing is a part of the game on if a write to the message board takes > 200ms does that affect the experience?

AWS DynamoDB has some examples of a realtime chat application using DynamoDB https://github.com/aws-samples/simple-websockets-chat-app

This seems like a promising route to go, but as I'm not experienced in the area, I need to gain more practical experience to make the call.