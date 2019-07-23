```javascript
const query = myQueryBuilder
    .SELECT({ $MIN: 'field' })
    .from('table')
    .get();

// SELECT MIN(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MIN: { field: 'fieldMIN' } })
    .from('table')
    .get();

// SELECT MIN(`field`) AS `fieldMIN` FROM `table`
```