```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: 'field' })
    .from('table')
    .get();

// SELECT COUNT(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: { field: 'fieldCOUNT' } })
    .from('table')
    .get();

// SELECT COUNT(`field`) AS `fieldCOUNT` FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $COUNT: { '*': 'COUNT' } })
    .from('table')
    .get();

// SELECT COUNT(*) AS `COUNT` FROM `table`
```