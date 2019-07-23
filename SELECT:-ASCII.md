```javascript
const query = myQueryBuilder
    .SELECT({ $ASCII: 'char' })
    .from('users')
    .get();

// SELECT ASCII(`char`) FROM `users`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $ASCII: { char: 'charASCII' } })
    .from('users')
    .get();

// SELECT ASCII(`char`) AS `charASCII` FROM `users`
```