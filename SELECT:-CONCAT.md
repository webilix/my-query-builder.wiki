```javascript
const query = myQueryBuilder
    .SELECT({ $CONCAT: 'field1', $ARGS: ['$string', 'field2'] })
    .from('table')
    .get();

// SELECT CONCAT(`field1`, 'string', `field2`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $CONCAT: 'name', $ARGS: ['$ ', 'family'] })
    .from('table')
    .get();

// SELECT CONCAT(`name`, ' ', `family`) FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $CONCAT: { field1: 'fieldCONCAT' }, $ARGS: ['$string', 'field2'] })
    .from('table')
    .get();

// SELECT CONCAT(`field1`, 'string', `field2`) AS `fieldCONCAT` FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $CONCAT: { name: 'fullname' }, $ARGS: ['$ ', 'family'] })
    .from('table')
    .get();

// SELECT CONCAT(`name`, ' ', `family`) AS `fullname` FROM `table`
```