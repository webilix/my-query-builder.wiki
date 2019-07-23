```javascript
const query = myQueryBuilder
    .SELECT({ $MAX: 'field' })
    .from('table')
    .get();

// SELECT MAX(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MAX: { field: 'fieldMAX' } })
    .from('table')
    .get();

// SELECT MAX(`field`) AS `fieldMAX` FROM `table`
```