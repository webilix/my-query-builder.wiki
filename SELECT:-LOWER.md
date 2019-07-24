```javascript
const query = myQueryBuilder
    .SELECT({ $LOWER: 'field' })
    .from('table')
    .get();

// SELECT LOWER(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $LOWER: { field: 'fieldLOWER' } })
    .from('table')
    .get();

// SELECT LOWER(`field`) AS `fieldLOWER` FROM `table`
```