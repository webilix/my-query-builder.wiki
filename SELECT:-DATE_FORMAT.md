```javascript
const query = myQueryBuilder
    .SELECT({ $DATE_FORMAT: 'field', $ARGS: ['$%Y-%m-%d %h:%i:%s'] })
    .from('table')
    .get();

// SELECT DATE_FORMAT(`field`, '%Y-%m-%d %h:%i:%s') FROM `table`
```

```javascript
const query = myQueryBuilder
    .SELECT({ $DATE_FORMAT: { field: 'fieldDATE_FORMAT' }, $ARGS: ['$%Y-%m-%d %h:%i:%s'] })
    .from('table')
    .get();

// SELECT DATE_FORMAT(`field`, '%Y-%m-%d %h:%i:%s') AS `fieldDATE_FORMAT` FROM `table`
```