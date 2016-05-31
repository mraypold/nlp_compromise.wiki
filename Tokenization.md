**Tokenization**, or **Lumping** is an important part of understanding the interpretation of terms.

Broadly, **[[Sentences|Sentence-parsing]]** are composed of a list of `Term` objects.

A lot of care, and subjective judgement, has been put into decisions about where and when to lump/split terms.
It is also a careful matter in which order things are lumped, while POS-judgements are being made.

To view the source, these judgements are performed in two places, [preliminary lumping](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/lumper.js), and [fancy lumping](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/fancy_lumping.js)

Treatment of phrasal verbs, like 'beef up', can be viewed [here](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/sentence/pos/passes/phrasal_verbs.js).

In brief, these combinations of terms should all resolve to one Term object.

* "John Smith"
* "John & Joes Co."
* "President of Mexico"
* "June the 5th"
* "a hundred and two"
* "5 books"
* "lock up"
* "Aircraft designer"
* "will have walked"
* "New York"
There is also a [list of common multi-word idioms](https://github.com/nlp-compromise/nlp_compromise/blob/master/src/data/multiples.js)