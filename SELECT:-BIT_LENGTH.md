```javascript
const query = myQueryBuilder
    .SELECT({ $BIT_LENGTH: 'field' })
    .from('table')
    .get();

// SELECT BIT_LENGTH(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $BIT_LENGTH: { field: 'fieldBIT_LENGTH' } })
    .from('table')
    .get();

// SELECT BIT_LENGTH(`field`) AS `fieldBIT_LENGTH` FROM `table`
```