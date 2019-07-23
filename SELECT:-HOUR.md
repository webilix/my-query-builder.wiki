```javascript
const query = myQueryBuilder
    .SELECT({ $HOUR: 'field' })
    .from('table')
    .get();

// SELECT HOUR(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $HOUR: { field: 'fieldHOUR' } })
    .from('table')
    .get();

// SELECT HOUR(`field`) AS `fieldHOUR` FROM `table`
```