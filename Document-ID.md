The client would want the full pathnames as search results without the server learning about the filenames. This is achieved by Document IDs.

A document ID is computed in the following manner:

1. Pad the TLF-relative pathname of the file to the next power of 2 (with zeroes)
2. Encrypt the padded pathname using `SecretBox.Seal` with a pathname key derived from the master secret and a deterministic nonce calculated from the pathname
3. Convert the encrypted bytes into base64 URL encoding

When a secure index with a specific document ID arrives at the search server, it is stored as `DOCUMENT_ID.idx`. If the document ID itself is too long as a single filename, delimiters are inserted into the document ID to break it down into folders (e.g. a secure index with document ID `dsa2382d_132dscsa1` could be stored as  `dsa2382d_132/dscsa1.idx`).
