```javascript
const query = myQueryBuilder
    .SELECT({ $TO_BASE64: 'field' })
    .from('table')
    .get();

// SELECT TO_BASE64(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $TO_BASE64: { field: 'fieldTO_BASE64' } })
    .from('table')
    .get();

// SELECT TO_BASE64(`field`) AS `fieldTO_BASE64` FROM `table`
```