```javascript
const query = myQueryBuilder
    .SELECT({ $LCASE: 'field' })
    .from('table')
    .get();

// SELECT LCASE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $LCASE: { field: 'fieldLCASE' } })
    .from('table')
    .get();

// SELECT LCASE(`field`) AS `fieldLCASE` FROM `table`
```