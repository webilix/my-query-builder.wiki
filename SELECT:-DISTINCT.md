```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: 'name' })
    .from('users')
    .get();

// SELECT DISTINCT(`name`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: { name: 'nameDISTINCT' } })
    .from('users')
    .get();

// SELECT DISTINCT(`name`) AS `nameDISTINCT` FROM `users`
```