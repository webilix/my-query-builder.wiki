```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ $NOT: { field: 'value' } })
    .get();

// SELECT * FROM `table` WHERE ((NOT (`field` = 'value')))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ $NOT: { field: 2 } })
    .get();

// SELECT * FROM `table` WHERE ((NOT (`field` = 2)))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ $NOT: { field: null } })
    .get();

// SELECT * FROM `table` WHERE ((NOT ISNULL(`field`)))
```

```javascript
const query = myQueryBuilder
    .SELECT()
    .from('table')
    .where({ $NOT: { field: { $IN: [1, 2] } } })
    .get();

// SELECT * FROM `table` WHERE ((NOT (`field` IN (1, 2))))
```