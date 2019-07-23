```javascript
const query = myQueryBuilder
    .SELECT({ $OCT: 'field' })
    .from('table')
    .get();

// SELECT OCT(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $OCT: { field: 'fieldOCT' } })
    .from('table')
    .get();

// SELECT OCT(`field`) AS `fieldOCT` FROM `table`
```