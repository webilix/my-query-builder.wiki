```javascript
const query = myQueryBuilder
    .SELECT({ $TRIM: 'field' })
    .from('table')
    .get();

// SELECT TRIM(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $TRIM: { field: 'fieldTRIM' } })
    .from('table')
    .get();

// SELECT TRIM(`field`) AS `fieldTRIM` FROM `table`
```