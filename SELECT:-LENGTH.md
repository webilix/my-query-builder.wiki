```javascript
const query = myQueryBuilder
    .SELECT({ $LENGTH: 'field' })
    .from('table')
    .get();

// SELECT LENGTH(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $LENGTH: { field: 'fieldLENGTH' } })
    .from('table')
    .get();

// SELECT LENGTH(`field`) AS `fieldLENGTH` FROM `table`
```