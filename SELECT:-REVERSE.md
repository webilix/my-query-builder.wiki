```javascript
const query = myQueryBuilder
    .SELECT({ $REVERSE: 'field' })
    .from('table')
    .get();

// SELECT REVERSE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $REVERSE: { field: 'fieldREVERSE' } })
    .from('table')
    .get();

// SELECT REVERSE(`field`) AS `fieldREVERSE` FROM `table`
```