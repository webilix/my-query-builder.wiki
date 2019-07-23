```javascript
const query = myQueryBuilder
    .SELECT({ $SUM: 'field' })
    .from('table')
    .get();

// SELECT SUM(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUM: { field: 'fieldSUM' } })
    .from('table')
    .get();

// SELECT SUM(`field`) AS `fieldSUM` FROM `table`
```