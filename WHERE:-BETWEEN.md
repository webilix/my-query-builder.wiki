```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $BETWEEN: [1, 10] } })
    .get();

// SELECT * FROM `table` WHERE ((`field` BETWEEN 1 AND 10))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $BETWEEN: ['a', 'z'] } })
    .get();

// SELECT * FROM `table` WHERE ((`field` BETWEEN 'a' AND 'z'))
```

```javascript
const timestamp = 297221025000;
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $BETWEEN: [{ $TIME: new Date(timestamp) }, { $TIME: new Date(timestamp + 3600 * 1000) }] } })
    .get();

// SELECT * FROM `table` WHERE ((`field` BETWEEN '01:23:45' AND '02:23:45'))
```