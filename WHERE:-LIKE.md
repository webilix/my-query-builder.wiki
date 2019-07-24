```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $LIKE: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((`field` LIKE '%value%'))
```