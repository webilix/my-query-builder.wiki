```javascript
const query = myQueryBuilder
    .SELECT({ $UCASE: 'field' })
    .from('table')
    .get();

// SELECT UCASE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $UCASE: { field: 'fieldUCASE' } })
    .from('table')
    .get();

// SELECT UCASE(`field`) AS `fieldUCASE` FROM `table`
```