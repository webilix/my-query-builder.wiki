```javascript
const query = myQueryBuilder
    .SELECT({ $AVG: 'field' })
    .from('table')
    .get();

// SELECT AVG(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $AVG: { field: 'fieldAVG' } })
    .from('table')
    .get();

// SELECT AVG(`field`) AS `fieldAVG` FROM `table`
```