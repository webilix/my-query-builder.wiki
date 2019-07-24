```javascript
const query = myQueryBuilder
    .SELECT({ $LEFT: 'field', $ARGS: [2] })
    .from('table')
    .get();

// SELECT LEFT(`field`, 2) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $LEFT: { field: 'fieldLEFT' }, $ARGS: [2] })
    .from('table')
    .get();

// SELECT LEFT(`field`, 2) AS `fieldLEFT` FROM `table`
```