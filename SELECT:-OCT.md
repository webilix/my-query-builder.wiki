```javascript
const query = myQueryBuilder
    .SELECT({ $OCT: 'number' })
    .from('users')
    .get();

// SELECT OCT(`number`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $OCT: { number: 'numberOCT' } })
    .from('users')
    .get();

// SELECT OCT(`number`) AS `numberOCT` FROM `users`
```