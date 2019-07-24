```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $RLIKE: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((`field` LIKE 'value%'))
```