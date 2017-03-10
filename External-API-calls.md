List of every external API calls
================================

Search
------

```
target: 'http://everyone.khresmoi.eu/hon-search/select',
```

Trustability
------------

```
target: 'http://everyone.khresmoi.eu/hon-search/trustability',
```

Translation
-----------

```
target: 'http://everyone.khresmoi.eu/hon-search/translation',
```

Disambiguator
-------------
Used by fathead. If information is found, a fathead element is shown with more data about the search.

```
target: 'http://everyone.khresmoi.eu/hon-search/khresmoiDisambiguator',
```

News feeds
----------

```
target: 'https://cloud.feedly.com/v3/search/feeds',
```

Suggest
-------
Used by autocomplete to find words.

```
target: 'http://everyone.khresmoi.eu/hon-terms-dictionary/suggest',
```

Spellcheck
-------
Used by autocomplete to find correct word orthograph.

```
target: 'http://everyone.khresmoi.eu/hon-search/suggest',
```

Autocorrect
-----------
Used by fathead. When a word is misspelled, a fathead is shown with correct spelling.

```
target: 'http://everyone.khresmoi.eu/hon-search/spell',
```

Question service
----------------
Used by autocomplete. Add questions when available.

```
target: 'http://everyone.khresmoi.eu/people-also-ask/questions',
```