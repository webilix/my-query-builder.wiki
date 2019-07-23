```javascript
const query = myQueryBuilder
    .SELECT({ $TIME: 'field' })
    .from('table')
    .get();

// SELECT TIME(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $TIME: { field: 'fieldTIME' } })
    .from('table')
    .get();

// SELECT TIME(`field`) AS `fieldTIME` FROM `table`
```