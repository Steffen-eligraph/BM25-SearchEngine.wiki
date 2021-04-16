# Description of the Smart Search Engine
(Summary of https://towardsdatascience.com/how-to-build-a-smart-search-engine-a86fca0d0795)

### Code Pipeline:
1. Tokenization:
> comes with spaCy library
> splits sentences into words/tokens, removes stop words/punctuation/whitespace and converts to lower case
2. Vectorization:
> comes with fastText of gensim library
> creates vector representation of words
> trained with the given data
3. Document vector:
> comes with BM25 of rank-bm25 library
> scoring of the documents
4. Similarity Search and Query results
> comes with non-metric-space library (NMSLIB)
> searching of results
