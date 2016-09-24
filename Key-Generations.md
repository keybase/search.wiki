The search client checks periodically for a Keybase rekey, which would happen if a device has been revoked by a user.

When a rekey has happened, the client:

* Generates a new master secret
* Schedules all the files for reindexing

In addition to that, a key version number is included in the document ID.

To search a word with multiple key generations:

1. The client asks the server about all the key versions in use on the server
2. The client sends an array of trapdoors, corresponding to the different key versions
3. The server picks the right trapdoor to use for each index file, depending on its document ID
