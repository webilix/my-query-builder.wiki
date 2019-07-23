```javascript
const query = myQueryBuilder
    .SELECT({ $DATE: 'field' })
    .from('table')
    .get();

// SELECT DATE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DATE: { field: 'fieldDATE' } })
    .from('table')
    .get();

// SELECT DATE(`field`) AS `fieldDATE` FROM `table`
```