```javascript
const query = myQueryBuilder
    .SELECT({ $HEX: 'number' })
    .from('users')
    .get();

// SELECT HEX(`number`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $HEX: { number: 'numberHEX' } })
    .from('users')
    .get();

// SELECT HEX(`number`) AS `numberHEX` FROM `users`
```