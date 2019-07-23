```javascript
const query = myQueryBuilder
    .SELECT({ $SUM: 'price' })
    .from('users')
    .get();

// SELECT SUM(`price`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUM: { price: 'priceSUM' } })
    .from('users')
    .get();

// SELECT SUM(`price`) AS `priceSUM` FROM `users`
```