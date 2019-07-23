```javascript
const query = myQueryBuilder
    .SELECT({ $FROM_BASE64: 'field' })
    .from('table')
    .get();

// SELECT FROM_BASE64(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $FROM_BASE64: { field: 'fieldFROM_BASE64' } })
    .from('table')
    .get();

// SELECT FROM_BASE64(`field`) AS `fieldFROM_BASE64` FROM `table`
```