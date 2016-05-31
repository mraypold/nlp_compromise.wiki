***nlp_comp*** has a crafty rule-based method for interpreting when a sentence begins and ends.
```javascript
nlp.text("Hi Dr. Miller the price is 4.59 for the U.C.L.A. Ph.Ds.").sentences.length
// 1
```

It can handle non-sentence uses of periods, exclamation marks, and question marks.
A newline is interpreted as a new sentence marker, since `v5.1.0`.
