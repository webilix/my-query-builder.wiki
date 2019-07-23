```javascript
const query = myQueryBuilder
    .SELECT({ $UNHEX: 'number' })
    .from('users')
    .get();

// SELECT UNHEX(`number`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $UNHEX: { number: 'numberUNHEX' } })
    .from('users')
    .get();

// SELECT UNHEX(`number`) AS `numberUNHEX` FROM `users`
```