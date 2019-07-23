```javascript
const query = myQueryBuilder
    .SELECT({ $ORD: 'field' })
    .from('table')
    .get();

// SELECT ORD(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $ORD: { field: 'fieldORD' } })
    .from('table')
    .get();

// SELECT ORD(`field`) AS `fieldORD` FROM `table`
```