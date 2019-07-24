```javascript
const query = myQueryBuilder
    .SELECT({ $UPPER: 'field' })
    .from('table')
    .get();

// SELECT UPPER(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $UPPER: { field: 'fieldUPPER' } })
    .from('table')
    .get();

// SELECT UPPER(`field`) AS `fieldUPPER` FROM `table`
```