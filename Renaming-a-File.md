The following is done when a file has been renamed:

1. The client calculates the two document IDs correspondent to the old and new pathnames.
2. The client makes a `RenameIndex` RPC call to the server with the two document IDs.
3. The server renames the local secure index files correspondent to the old document ID so that it now matches the new one.