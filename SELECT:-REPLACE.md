```javascript
const query = myQueryBuilder
    .SELECT({ $REPLACE: 'field', $ARGS: ['$ftom', '$to'] })
    .from('table')
    .get();

// SELECT REPLACE(`field`, 'ftom', 'to') FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $REPLACE: { field: 'fieldREPLACE' }, $ARGS: ['$ftom', '$to'] })
    .from('table')
    .get();

// SELECT REPLACE(`field`, 'ftom', 'to') AS `fieldREPLACE` FROM `table`
```