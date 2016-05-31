Part-of-Speech refers to whether a term is being used as a `Verb, Noun, Adjective`, or so on.
It's important to have a sense of how a word is being used, to know which methods & transformations are appropriate for each word. In nlp_compromise, a term may have any number of POS tags, like:
```javascript
nlp.sentence("John's family").terms[0].pos
// {
//  Person:true, 
//  Noun:true, 
//  Possessive:true
// }
```

The [brill-based](https://en.wikipedia.org/wiki/Brill_tagger) pos-tagger used in nlp_compromise briefly works as follows:
```
* Lexicon lookup for known-words and their most-frequent tag, like *'walk'*
* Suffix/Regex patterns to identify unknown words, like *'All mimsy were the borogoves'*
* Sentence-level post-processing to identify mis-characterized terms, like *'walk the walk' (Verb the Noun)*
```
you can view the high-level source [here](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/tagger.js#L52).

Some tags in nlp_comp are 

nlp_compromise does not use a standard tagset, and avoids opaque naming-schemes.
You can find an up-to-date version of the tagset [here](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/parts_of_speech.js#L57)