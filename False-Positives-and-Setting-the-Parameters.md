Since secure index is backed by a bloom filter, false positives are possible, as a slot in the bloom filter could be set to true by a different keyword. To eliminate the false positives, we download all the files possibly containing the keyword and then perform a local search.

The false positive rate is given by ![equation](http://latex.codecogs.com/gif.latex?2%5E%7B-%5Cln2%5Ctimes%5Cfrac%7Bm%7D%7Bn%7D%7D) (`n`: estimated number of unique words in the TLF; `m`: the size of the bloom filter, same as `bf_size`).

To choose the parameters:

1. Pick the desired false positive rate `fp_rate`.
2. Calculate the number of salts to generate `r = -log2(fp_rate)`.  This is also the number of bloom filter slot correspondent to each keyword.
3. Determine the size of bloom filter `bf_size = nr / ln 2` (`n`: estimated number of unique words in the TLF).

The only two parameters to be manually configured are `fp_rate` and `n` (number of unique words).

After various tests, we recommend the following parameters for English files:
```
fp_rate := 0.000001
n := 100000
```
