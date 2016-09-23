The search scheme consists of a server and multiple clients communicating through RPC calls with TLS support.

## Server
* Stores the secure indexes
* Performs searches on the indexes with the trapdoor provided by the client
* Updates the indexes upon the client’s request

## Client
* Builds the secure indexes and sends them to server
* Sends index update requests to the server when files have been updated (currently through periodic checks on the KBFS folder)
* Builds the trapdoor for the search keyword, sends the trapdoor to the server and translates the server search result to pathnames
