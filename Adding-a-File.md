When a file has been added to KBFS, we go through the following procedure:

1. The search client builds the secure index for the file, and computes the document ID.
2. The client sends the index together with the document ID to the search server.
3. The server stores the index as described in [Document ID](https://github.com/keybase/search/wiki/Document-ID).