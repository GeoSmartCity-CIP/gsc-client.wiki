# Unit Testing

For unit testing we use tool [**nodeunit**](https://github.com/caolan/nodeunit).

### Create test file
These test files are located in `test` directory. So if your feature is called ``datagrid.js`` you will create test file in this location: `test/datagrid/datagrid.test.js`


```javascript
//load external library - gsc.js
var gsc = require('../../src/datagrid/datagrid');

//test task
exports.isDatagridEmpty = function(test) {
  var datagrid = new Datagrid();
  test.ok(datagrid.getRows().length == 0, "New Datagrid has 0 rows.");
  test.done();
};
```

### Run tests
For run the tests simply type this command:
```npm test``` or ```grunt nodeunit```


