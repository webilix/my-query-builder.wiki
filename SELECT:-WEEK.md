```javascript
const query = myQueryBuilder
    .SELECT({ $WEEK: 'field' })
    .from('table')
    .get();

// SELECT WEEK(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $WEEK: { field: 'fieldWEEK' } })
    .from('table')
    .get();

// SELECT WEEK(`field`) AS `fieldWEEK` FROM `table`
```