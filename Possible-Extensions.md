## Design a UI

When the server returns the list of possible documents, instead of showing them after performing the local search to eliminate the false positives, we first show all the possible documents. And when a document has been checked, a check-mark or a cross appears next to the document, depending on whether that document is a false positive.

## Frequency-Based Rankings

Instead of sorting the search results by name, we could also rank the search results based on word occurrence. This would be useful together with the UI, in which case we could start checking the documents with the most word occurrences and serve the results early to the user.

Possible approach: Instead of adding “keyword” to the index, we add “keyword#1”, “keyword#2”, “keyword#4”, “keyword#8”... to the index.
Seeing a “keyword#NUM” in the index means that the word has appeared at least `NUM` times in the document. However, this is still not an exact ranking and this will increase index sizes and network traffic.

## Integrate File Notification

The client currently scans the TLFs periodically to detect file edits and additions. The drawback is that the indexing is not simultaneous and that file deletions and renames are not easily detected.

Ideally, we would want to sign up as a listener for file notifications of KBFS. And then we can update the indexes when files are updated, instead of relying on the periodic checks. Currently, all the RPC functions are done, the only thing left to do is to listen for and handle the notifications.

## Use Cuckoo Filter

Use cuckoo filters instead of bloom filters to back the secure indexes. This will allow deletions of keywords in the indexes and reduce the probability of false positives.

## Further Compress Sparse Bit Arrays

The bit array serialization is now based on a third-party library. It seems that there are a lot of zero bytes in the serialized bit array. Probably we can implement a serialization on our own that's more efficient. This will reduce the index sizes and network traffic.

## Add Zero Knowledge Proofs for Secure Indexes

When the client sends a secure index to the server, the two parties perform a ZKP to prove that the index is a valid index. This will prevent malicious uploads of invalid indexes as DOS attacks.