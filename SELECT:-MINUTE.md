```javascript
const query = myQueryBuilder
    .SELECT({ $MINUTE: 'field' })
    .from('table')
    .get();

// SELECT MINUTE(`field`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $MINUTE: { field: 'fieldMINUTE' } })
    .from('table')
    .get();

// SELECT MINUTE(`field`) AS `fieldMINUTE` FROM `table`
```