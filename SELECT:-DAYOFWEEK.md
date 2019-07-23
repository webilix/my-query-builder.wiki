```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFWEEK: 'field' })
    .from('table')
    .get();

// SELECT DAYOFWEEK(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFWEEK: { field: 'fieldDAYOFWEEK' } })
    .from('table')
    .get();

// SELECT DAYOFWEEK(`field`) AS `fieldDAYOFWEEK` FROM `table`
```