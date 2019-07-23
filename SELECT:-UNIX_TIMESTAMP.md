```javascript
const query = myQueryBuilder
    .SELECT({ $UNIX_TIMESTAMP: 'field' })
    .from('table')
    .get();

// SELECT UNIX_TIMESTAMP(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $UNIX_TIMESTAMP: { field: 'fieldUNIX_TIMESTAMP' } })
    .from('table')
    .get();

// SELECT UNIX_TIMESTAMP(`field`) AS `fieldUNIX_TIMESTAMP` FROM `table`
```