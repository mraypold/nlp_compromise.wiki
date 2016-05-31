The nlp_compromise lexicon is a javascript object containing a seed of known-words, and their most-likely part-of-speech.

it can be retrieved and inspected with:
```javascript
nlp.lexicon()
//{
//  nice: 'Adjective',
//  walk: 'Infinitive'
//...
```
It's built at run-time through conjugation and transformation of a [few seed datasets](https://github.com/nlp-compromise/nlp_compromise/tree/master/src/data).
As of v5.0.0, the lexicon is `15,259` terms.

It's not intended to be used independently, as it is been diffed with the word-suffix rules, as to not offer redundant classification.

You can manipulate it directly, or by passing in an object with your own terms:
```javascript
// augment it
lexicon["apple"] = "Person"
// use it for the pos-tagging
let s = nlp.sentence('apple', {lexicon:lexicon});
console.log(s.tags());
// ['Person']
```
