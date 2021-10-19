Welcome to the whirlpool wiki!

Oct 19, 2021

I spent a lot of time recently updating the codebase to use the latest versions of Netty and Kafka. I also added a React frontend.

## Highlights
- updated to Netty 5.0.0-alpha2
- updated to Kafka 3.0.0
- fixed all thread leaks
- fixed all memory leaks
- fixed cleanup when client disconnects
- only use one Kafka producer for the server instead of one per client connection
- fixed thread factories being recreated all the time
- added refresh command to services
- rewrote stock and weather services to work without Yahoo's removed APIs
- added a React website that uses Websockets, handles server going down, auto-login with cookie, all Functional components, Hooks, etc.