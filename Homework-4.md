## Word Analogy

Given a pair of words (e.g., `king` and `male`), your task is to find the most similar pair (e.g., `queen` and `female`) using word vectors and their cosine similarities.

* Download the word vectors: [`w2v.bin`](http://www.mathcs.emory.edu/%7Echoi/courses/cs329/dat/w2v.bin).
* Modify [`w2v.py`](https://github.com/emory-courses/cs329/blob/master/src/distributional_semantics/w2v.py) such that:
 * Measure the cosine similarities between every pair of words.
 * For each pair of words, find the top-k similar pairs, where `k = 1`.

Create a folder `hw4` and submit your code `hw4.py` and the output `hw4.txt` in the following format:
```
word-1 top-11 top-12 ... top-1k
...
word-n top-n1 top-n2 ... top-nk 
```
