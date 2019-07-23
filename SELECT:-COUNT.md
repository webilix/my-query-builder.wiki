```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: 'name' })
    .from('users')
    .get();

// SELECT COUNT(`name`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: { name: 'nameCOUNT' } })
    .from('users')
    .get();

// SELECT COUNT(`name`) AS `nameCOUNT` FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: { '*': 'COUNT' } })
    .from('users')
    .get();

// SELECT COUNT(*) AS `COUNT` FROM `users`
```