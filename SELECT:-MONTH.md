```javascript
const query = myQueryBuilder
    .SELECT({ $MONTH: 'field' })
    .from('table')
    .get();

// SELECT MONTH(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MONTH: { field: 'fieldMONTH' } })
    .from('table')
    .get();

// SELECT MONTH(`field`) AS `fieldMONTH` FROM `table`
```