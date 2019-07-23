```javascript
const query = myQueryBuilder
    .SELECT({ $BIN: 'field' })
    .from('table')
    .get();

// SELECT BIN(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $BIN: { field: 'fieldBIN' } })
    .from('table')
    .get();

// SELECT BIN(`field`) AS `fieldBIN` FROM `table`
```