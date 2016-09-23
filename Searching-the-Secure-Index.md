To check if a keyword `w` exists in the document corresponding to a specific secure index, we use the following procedure.

## Key Setup
Same as in [Building the Secure Index](https://github.com/keybase/search/wiki/Building-the-Secure-Index).

## Computing the Trapdoor
Compute the trapdoor `(t_1, t_2, ..., t_n)` via `t_i = HMAC(w, k_i)`.

## Checking the Trapdoor
1. Read `nonce` and the size of the bloom filter `bf_size` from the index file.
2. Compute the codeword `(c_1, c_2, ..., c_n)` via `c_i = HMAC(nonce, t_i)`.
3. For each codeword `c_i`, mod it by `bf_size`, and check the corresponding slot in the bloom filter. If the slot corresponds to `false`, stop the check and return `false`.
4. Return `true`.