```javascript
const query = myQueryBuilder
    .SELECT({ $RTRIM: 'field' })
    .from('table')
    .get();

// SELECT RTRIM(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $RTRIM: { field: 'fieldRTRIM' } })
    .from('table')
    .get();

// SELECT RTRIM(`field`) AS `fieldRTRIM` FROM `table`
```