```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: 'name' })
    .from('users')
    .get();

// SELECT DISTINCT(`name`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: { name: 'distinctName' } })
    .from('users')
    .get();

// SELECT DISTINCT(`name`) AS `distinctName` FROM `users`
```