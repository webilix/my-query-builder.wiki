```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTRING: 'field', $ARGS: [2] })
    .from('table')
    .get();

// SELECT SUBSTRING(`field`, 2) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTRING: 'field', $ARGS: [2, 10] })
    .from('table')
    .get();

// SELECT SUBSTRING(`field`, 2, 10) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTRING: { field: 'fieldSUBSTRING' }, $ARGS: [2] })
    .from('table')
    .get();

// SELECT SUBSTRING(`field`, 2) AS `fieldSUBSTRING` FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $SUBSTRING: { field: 'fieldSUBSTRING' }, $ARGS: [2, 10] })
    .from('table')
    .get();

// SELECT SUBSTRING(`field`, 2, 10) AS `fieldSUBSTRING` FROM `table`
```