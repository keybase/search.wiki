When a file is deleted from a KBFS folder with search enabled, the following is done:

1. The search client calculates the document ID correspondent to the delete pathname.
2. The search client sends a `DeleteIndex` RPC call with the document ID to the search server.
3. The search server removes the index file correspondent to the document ID.