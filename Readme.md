# Select

Select adds item selection capabilities to a DataTable. Items can be rows, columns or cells, which can be selected independently, or together. Item selection can be particularly useful in interactive tables where users can perform some action on the table such as editing.


## Installation

The primary way to obtain Select is to use the [DataTables download builder](https://datatables.net/download/) and select the "Select" option, along with any other components (and styling) you want to use in your tables.

The download builder provides instructions for how to use the software via the [DataTables CDN](https://cdn.datatables.net), or via a package manager such as NPM ([`datatables.net-select`](https://www.npmjs.com/package/datatables.net-select)).

See the [documentation](https://datatables.net/manual/extensions/select/installation) for full details.


## Basic usage

Select is initialised using the `select` option in the DataTables constructor - a simple boolean `true` will enable the feature. Further options can be specified using this option as an object - see the documentation for details.

Example:

```js
new DataTable('#myTable', {
    select: true
});
```


## Documentation / support

* [Documentation](https://datatables.net/extensions/select/)
* [DataTables support forums](http://datatables.net/forums)


## GitHub

If you fancy getting involved with the development of Select and help make it better, please refer to its [GitHub repo](https://github.com/DataTables/Select).

