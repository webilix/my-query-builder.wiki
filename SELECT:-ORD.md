```javascript
const query = myQueryBuilder
    .SELECT({ $ORD: 'char' })
    .from('users')
    .get();

// SELECT ORD(`char`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $ORD: { char: 'charORD' } })
    .from('users')
    .get();

// SELECT ORD(`char`) AS `charORD` FROM `users`
```