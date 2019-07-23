```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFYEAR: 'field' })
    .from('table')
    .get();

// SELECT DAYOFYEAR(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFYEAR: { field: 'fieldDAYOFYEAR' } })
    .from('table')
    .get();

// SELECT DAYOFYEAR(`field`) AS `fieldDAYOFYEAR` FROM `table`
```