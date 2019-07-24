```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $NE: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((`field` <> 'value'))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $NE: 2 } })
    .get();

// SELECT * FROM `table` WHERE ((`field` <> 2))
```


```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $NE: { $DATE: new Date() } } })
    .get();

// SELECT * FROM `table` WHERE ((`field` <> '1979-06-03'))
```


```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ field: { $NE: { $YEAR: new Date() } } })
    .get();

// SELECT * FROM `table` WHERE ((`field` <> 1979))
```