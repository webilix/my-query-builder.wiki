```javascript
const query = myQueryBuilder
    .SELECT({ $AVG: 'price' })
    .from('users')
    .get();

// SELECT AVG(`price`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $AVG: { price: 'priceAVG' } })
    .from('users')
    .get();

// SELECT AVG(`price`) AS `priceAVG` FROM `users`
```