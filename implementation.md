# Trie Indexes
For the classifier to be precise, we created trie indexes for both organisations and responsibility asignments. Both are created the same way, except that we use a different ration for the most frequent stems. The idea behind the trie indexes is that certain features will be created for the classifier based on these indexes. A feature example is the number of unique patterns found in the trie indexes for a given paragraph inside the PDF file.

# Features used
For each paragraph inside the Greek Government Gazette file we remove the stop-words, stem the paragraph and extract the following features:

## RespA Features
MatchedPatternsCount: Number of trie index patterns found

UnqMatchedPatternsCount: Number of unique trie index patterns found

TotalMatchingCharacters: Total number of common characters found in all the matched trie index patterns

SumMatchingEntries: The sum of the weights of the patterns found

SumMatchingEntriesLength: The sum of the weights of the patterns found multiplied by the length of the pattern in characters

Matching Unigrams

Matching Bigrams

TotalMatchingRatio: Total matching characters divided by the length of the stemmed paragraph

Unique Matching Unigrams

Unique Matching Bigrams

Several features that indicate whether the sentence starts with bullets (Parenthesis or not, numerical or not

## Organisational Features

OrgTotalMatchingCharacters

OrgMatchingUnigrams

OrgMatchingBigrams

Bullet features

The features above are similar to the RespA features but they are extracted by the organisational trie index.

---

**For more information on the specifics of the aforementioned functionalities or how to use them and more, please visit: [Use](https://github.com/kontopoulos/gsoc2018-GG-extraction/wiki/use)**.

**Since these methods are not perfect, any contribution is more than welcome**.