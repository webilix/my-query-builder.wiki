```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $EQ: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((`field` = 'value'))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $EQ: 2 } })
    .get();

// SELECT * FROM `table` WHERE ((`field` = 2))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $EQ: new Date() } })
    .get();

// SELECT * FROM `table` WHERE ((`field` = '1979-06-03 01:23:45'))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $EQ: { $DATE: new Date() } } })
    .get();

// SELECT * FROM `table` WHERE ((`field` = '1979-06-03'))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $EQ: { $TIME: new Date() } } })
    .get();

// SELECT * FROM `table` WHERE ((`field` = '01:23:45'))
```
