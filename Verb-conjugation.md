nlp_comp has a rule-based method guess the current form of a verb, and also transform it into *all* other forms of english verb. Yeah.
```javascript
nlp.verb("speak").conjugate();
// { past: 'spoke',
//   infinitive: 'speak',
//   gerund: 'speaking',
//   actor: 'speaker',
//   present: 'speaks',
//   future: 'will speak',
//   perfect: 'have spoken',
//   pluperfect: 'had spoken',
//   future_perfect: 'will have spoken'
// }

//similarly,
nlp.verb("spoken").conjugate();
// { past: 'spoke',
//   infinitive: 'speak',
//   gerund: 'speaking',
//   actor: 'speaker',
//   present: 'speaks',
//   future: 'will speak',
//   perfect: 'have spoken',
//   pluperfect: 'had spoken',
//   future_perfect: 'will have spoken'
// }

//and also:
nlp.verb("speaking").conjugation();
// "gerund"
```

This works by first, [converting it into infinitive form](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/to_infinitive.js), then [converting from infinitive, to all forms](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/from_infinitive.js). 

It's able to get [high-80%'s](https://github.com/nlp-compromise/nlp_compromise/tree/master/test/perf_tests/conjugate_test/nodebox) on the [nodeboxLinguistics testset](https://github.com/silentrob/tense/blob/master/lib/verb.txt)

If you find mis-conjugated verb, review [which rule](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/term/verb/conjugate/suffix_rules.js) is misbehaving, or if the verb is a unique, irregular form, add it to the [irregular verb list](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/data/irregular_verbs.js).