The secure index is based on [bloom filters](https://en.wikipedia.org/wiki/Bloom_filter).  Each secure index is backed by one bloom filter. To index a document, we use the following procedure.

## Key Setup
1. Fetch the master secret `ms` from the TLF, if `ms` has not been set up yet, randomly generate the master secret and write it to the TLF.
2. Fetch the salts `s_1, s_2, ..., s_r` for the TLF from the search server.  The server will generate the salts if they are not already present.
3. Derive the keys `k_1, k_2, ..., k_r` via `k_i = PBKDF2(ms, s_i)`.

## Scanning the Document
Generate the random nonce `nonce` for the document, and tokenize it into keywords. For each keyword `w`:

1. Compute the trapdoor `(t_1, t_2, ..., t_r)` via `t_i = HMAC(w, k_i)`.
2. Compute the codeword `(c_1, c_2, ..., c_r)` via `c_i = HMAC(nonce, t_i)`.
3. For each codeword `c_i`, mod it by the size of the bloom filter `bf_size` (see: [False Positives and Setting the Parameters](https://github.com/keybase/search/wiki/False-Positives-and-Setting-the-Parameters)), and set the corresponding slot in the bloom filter to be true.

After going through the entire document, serialize the bloom filter and store it together with some metadata (`nonce`, `bf_size`, and type of hash function).