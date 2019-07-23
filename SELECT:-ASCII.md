```javascript
const query = myQueryBuilder
    .SELECT({ $ASCII: 'field' })
    .from('table')
    .get();

// SELECT ASCII(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $ASCII: { field: 'fieldASCII' } })
    .from('table')
    .get();

// SELECT ASCII(`field`) AS `fieldASCII` FROM `table`
```