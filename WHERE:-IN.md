```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $IN: ['a', 'b', 'c', 'd'] } })
    .get();

// SELECT * FROM `table` WHERE ((`field` IN ('a', 'b', 'c', 'd')))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $IN: [1, 2, 3, 4, 5] } })
    .get();

// SELECT * FROM `table` WHERE ((`field` IN (1, 2, 3, 4, 5)))
```