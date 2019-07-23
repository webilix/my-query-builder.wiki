```javascript
const query = myQueryBuilder
    .SELECT({ $MONTHNAME: 'field' })
    .from('table')
    .get();

// SELECT MONTHNAME(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MONTHNAME: { field: 'fieldMONTHNAME' } })
    .from('table')
    .get();

// SELECT MONTHNAME(`field`) AS `fieldMONTHNAME` FROM `table`
```