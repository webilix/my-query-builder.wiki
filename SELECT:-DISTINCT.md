```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: 'field' })
    .from('table')
    .get();

// SELECT DISTINCT(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DISTINCT: { field: 'fieldDISTINCT' } })
    .from('table')
    .get();

// SELECT DISTINCT(`field`) AS `fieldDISTINCT` FROM `table`
```