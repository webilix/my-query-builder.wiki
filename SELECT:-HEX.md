```javascript
const query = myQueryBuilder
    .SELECT({ $HEX: 'field' })
    .from('table')
    .get();

// SELECT HEX(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $HEX: { field: 'fieldHEX' } })
    .from('table')
    .get();

// SELECT HEX(`field`) AS `fieldHEX` FROM `table`
```