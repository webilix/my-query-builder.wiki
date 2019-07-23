```javascript
const query = myQueryBuilder
    .SELECT({ $SECOND: 'field' })
    .from('table')
    .get();

// SELECT SECOND(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SECOND: { field: 'fieldSECOND' } })
    .from('table')
    .get();

// SELECT SECOND(`field`) AS `fieldSECOND` FROM `table`
```