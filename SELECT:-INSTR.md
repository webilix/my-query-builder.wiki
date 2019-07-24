```javascript
const query = myQueryBuilder
    .SELECT({ $INSTR: 'field', $ARGS: ['$search'] })
    .from('table')
    .get();

// SELECT INSTR(`field`, 'search') FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $INSTR: { field: 'fieldINSTR' }, $ARGS: ['$search'] })
    .from('table')
    .get();

// SELECT INSTR(`field`, 'search') AS `fieldINSTR` FROM `table`
```