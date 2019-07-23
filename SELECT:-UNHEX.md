```javascript
const query = myQueryBuilder
    .SELECT({ $UNHEX: 'field' })
    .from('table')
    .get();

// SELECT UNHEX(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $UNHEX: { field: 'fieldUNHEX' } })
    .from('table')
    .get();

// SELECT UNHEX(`field`) AS `fieldUNHEX` FROM `table`
```