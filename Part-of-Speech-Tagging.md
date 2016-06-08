Part-of-Speech refers to whether a term is being used as a `Verb, Noun, Adjective`, or so on.
It's important to have a sense of how a word is being used, to know which methods & transformations are appropriate for each word. In `nlp_compromise`, a term may have any number of POS tags, like:

```javascript
nlp.sentence("John's family").terms[0].pos /* => 
{
  Person: true, 
  Noun: true, 
  Possessive: true
} */
```


