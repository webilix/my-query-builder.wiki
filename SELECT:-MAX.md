```javascript
const query = myQueryBuilder
    .SELECT({ $MAX: 'price' })
    .from('users')
    .get();

// SELECT MAX(`price`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MAX: { price: 'priceMAX' } })
    .from('users')
    .get();

// SELECT MAX(`price`) AS `priceMAX` FROM `users`
```