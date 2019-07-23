```javascript
const query = myQueryBuilder
    .SELECT({ $BIN: 'number' })
    .from('users')
    .get();

// SELECT BIN(`number`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $BIN: { number: 'numberBIN' } })
    .from('users')
    .get();

// SELECT BIN(`number`) AS `numberBIN` FROM `users`
```