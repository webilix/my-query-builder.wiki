```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: 'value' })
    .get();

// SELECT * FROM `table` WHERE ((`field` = 'value'))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: 2 })
    .get();

// SELECT * FROM `table` WHERE ((`field` = 2))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: null })
    .get();

// SELECT * FROM `table` WHERE (ISNULL(`field`))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: new Date() })
    .get();

// SELECT * FROM `table` WHERE ((`field` = '2019-07-24 05:24:20'))
```
