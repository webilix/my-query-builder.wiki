```javascript
const query = myQueryBuilder
    .SELECT({ $SPACE: 'field' })
    .from('table')
    .get();

// SELECT SPACE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SPACE: { field: 'fieldSPACE' } })
    .from('table')
    .get();

// SELECT SPACE(`field`) AS `fieldSPACE` FROM `table`
```