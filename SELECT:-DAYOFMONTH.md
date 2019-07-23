```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFMONTH: 'field' })
    .from('table')
    .get();

// SELECT DAYOFMONTH(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DAYOFMONTH: { field: 'fieldDAYOFMONTH' } })
    .from('table')
    .get();

// SELECT DAYOFMONTH(`field`) AS `fieldDAYOFMONTH` FROM `table`
```