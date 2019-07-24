```javascript
const query = myQueryBuilder
    .SELECT({ $FORMAT: 'field', $ARGS: [2] })
    .from('table')
    .get();

// SELECT FORMAT(`field`, 2) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $FORMAT: 'field', $ARGS: [2, '$de_DE'] })
    .from('table')
    .get();

// SELECT FORMAT(`field`, 2, 'de_DE') FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $FORMAT: { field: 'fieldFORMAT' }, $ARGS: [2] })
    .from('table')
    .get();

// SELECT FORMAT(`field`, 2) AS `fieldFORMAT` FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $FORMAT: { field: 'fieldFORMAT' }, $ARGS: [2, '$de_DE'] })
    .from('table')
    .get();

// SELECT FORMAT(`field`, 2, 'de_DE') AS `fieldFORMAT` FROM `table`
```