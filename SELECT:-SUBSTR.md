```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTR: 'field', $ARGS: [2] })
    .from('table')
    .get();

// SELECT SUBSTR(`field`, 2) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTR: 'field', $ARGS: [2, 10] })
    .from('table')
    .get();

// SELECT SUBSTR(`field`, 2, 10) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTR: { field: 'fieldSUBSTR' }, $ARGS: [2] })
    .from('table')
    .get();

// SELECT SUBSTR(`field`, 2) AS `fieldSUBSTR` FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTR: { field: 'fieldSUBSTR' }, $ARGS: [2, 10] })
    .from('table')
    .get();

// SELECT SUBSTR(`field`, 2, 10) AS `fieldSUBSTR` FROM `table`
```