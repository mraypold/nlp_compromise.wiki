The `nlp_compromise` lexicon is a javascript object containing a seed of known words, and their most likely part-of-speech.

It can be retrieved and inspected with the `nlp.lexicon()` method:

```javascript
nlp.lexicon() /* =>
{
 nice: 'Adjective',
 walk: 'Infinitive'
 ...
} */
```
It's built at runtime through conjugation and transformation of a [few seed datasets](https://github.com/nlp-compromise/nlp_compromise/tree/master/src/data).

It's not intended to be used independently, as it is been diffed with the word-suffix rules, as to not offer redundant classification.

#Adding words
the lexicon is built to be dynamically updated and changed, to fit your particular nlp uses.
The keys in the lexicon should be [normalized](./Normalization) terms, (in lowercase), and the values map to the new Part-of-Speech.

```javascript
lexicon = nlp.lexicon()
lexicon["apple"] = "Person" // augment it
let s = nlp.sentence('apples are nice', {lexicon:lexicon}); // use the new lexicon for tagging
console.log(s.tags()); // apples are now people => ['Person', 'Copula', 'Adjective']
```
or alternatively:

```javascript
let lex = nlp.lexicon({'apple': 'Person',
                       'jackie': 'Adverb',
                       'amazing': 'Noun'
                       });
let s = nlp.sentence('apple jackie amazing', {lexicon:lexicon}); // use the new lexicon for tagging
console.log(s.tags()); // => ['Person', 'Adverb', 'Noun']
```