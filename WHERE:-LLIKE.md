```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $LLIKE: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((`field` LIKE '%value'))
```