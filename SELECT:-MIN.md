```javascript
const query = myQueryBuilder
    .SELECT({ $MIN: 'price' })
    .from('users')
    .get();

// SELECT MIN(`price`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MIN: { price: 'priceMIN' } })
    .from('users')
    .get();

// SELECT MIN(`price`) AS `priceMIN` FROM `users`
```