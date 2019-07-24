```javascript
const query = myQueryBuilder
    .SELECT({ $LTRIM: 'field' })
    .from('table')
    .get();

// SELECT LTRIM(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $LTRIM: { field: 'fieldLTRIM' } })
    .from('table')
    .get();

// SELECT LTRIM(`field`) AS `fieldLTRIM` FROM `table`
```