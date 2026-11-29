# Bloom Filter
## May 29th, 2026

A Bloom filter is a probabilistic data structure that is used to test set membership. It will return either: the element is **definitely** **not** in the set, or the element **may be** in the set. For the latter case, the caller may check the underlying data source to verify if the element is actually in the set.

The filter can produce false positives: the filter can return “maybe” while the element is not actually in the set. However, it will never produce false negatives: where the filter returns “no” and the element is actually in the set. Bloom filters are useful in systems where a lookup is expensive — if an element is not in the set, the filter allows the caller to bypass the lookup entirely.

Under the hood, the Bloom filter consists of a bit array of size `m` and a set of `k` hash functions that take an element and return an integer between 0 and `m-1`. At initialization, the bits are all zeroed. 

When an element is added to the set, the element is hashed through each of the `k` hash functions, collecting a set of array indexes. The bits in the array indexes are all set to 1. Bits are only ever set, never cleared, so once an element’s bits are 1, they will never change. That allows the filter to never produce a false negative.

At lookup time, the given element is hashed via the `k` hash functions to produce another set of array indexes. If any of those bits are 0, the element is definitely not in the set. If all are 1, the element may be in the set.

```
m = 5, k = 2

index:           0   1   2   3   4
insert "hello" [ 1 | 0 | 0 | 1 | 0 ]   h1 = 0, h2 = 3

lookup "foo"   h1 = 1, h2 = 3  -> bit 1 is 0   -> definitely not
lookup "cat"   h1 = 0, h2 = 3  -> both bits 1  -> maybe (false positive)
```

As we insert more items into the set, more bits in the array are set to 1. Eventually, a lookup for an element we never inserted can find its resulting `k` bits already set to 1, each set by some other element. The Bloom filter here returns “maybe”, which results in a false positive. As the array has a fixed size, the false positive rate grows as the number of elements inserted grows.

A classic Bloom filter cannot remove elements. Zeroing an element’s `k` bits could clear a bit another element relies on, making that element look absent. The filter also cannot be resized, as that would require rehashing all past elements, which the filter does not store. Many, many variants of the classic Bloom filter exist to address these problems. Some of these include the [counting Bloom filter](https://en.wikipedia.org/wiki/Counting_Bloom_filter) or the [cuckoo filter](https://en.wikipedia.org/wiki/Cuckoo_filter).