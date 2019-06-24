
Re-architecture High-level goals:
- [X] Remove the REPL integrated into the base application
- [X] Re-implement REPL/cli as a stand-alone application that communicates with the base application via an api and behaves very similarly to the base python interactive interpreter.
- [X] Re-architect the base application to run as a daemon
- [ ] (In progress) Implement a client/server api accessible from python bindings, REST, web sockets, and natively accessible by the daemon*
- [X] Implement a means of recording python scripts within the cli client
- [ ] (In progress) Implement a means of submitting recorded scripts to the daemon
- [ ] (In progress) Implement a means of scheduling scripts to be run by the daemon
- [ ] (In progress) Implement a means of manually running scripts on the daemon
- [ ] Adding a sqlite database for managing state between startups of the daemon
- [ ] Re-architecting the plugin interface to allow plugins access to the database and api
- [ ] Implement a robust set of API endpoints that will enable creation of more complex, interactive clients
- [ ] (In Progress) Create a proof of concept browser based client with WebGL 
- [ ] (In Progress/Testing) Update event-ing model to a publisher-subscriber pattern to reduce the number of asyncio.Queues being used.

[View Changes to project](https://github.com/moe-serifu-circle/moe-serifu-agent/compare/master...jghibiki:master)


\*Natively by the daemon means that when a script is being run by the daemon, any interactions with the api will be called natively within the daemon and will not require using the REST or web sockets endpoints directly.