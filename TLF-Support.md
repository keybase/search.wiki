The search scheme also supports searching across TLFs.

The search server maintains the secure indexes for each TLF, stored under a folder named after the TLF ID. Each TLF has its own

* Master secret
* Pathname key
* Bloom filter size

When searching for a word, the client generates a trapdoor for each TLF and sends a search request for each TLF to a search server. This can be easily parallelized by requesting different servers to search on different TLFs.
