```javascript
const query = myQueryBuilder
    .SELECT({ $YEAR: 'field' })
    .from('table')
    .get();

// SELECT YEAR(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $YEAR: { field: 'fieldYEAR' } })
    .from('table')
    .get();

// SELECT YEAR(`field`) AS `fieldYEAR` FROM `table`
```