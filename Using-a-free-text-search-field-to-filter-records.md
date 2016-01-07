# Using a free text search field to filter records

The solution for this often occurring problem is not exactly straightforward, especially not when you are (relatively) new to SproutCore.

The solution exists of using two controllers instead of one, where one controller contains the full list of records, and the second controller only contains the filtered records. The contents of the search field is bound to one of the controllers, and whenever the search content changes, the records will be filtered.
If a uses selects a record from the filtered set, the selection will be set on the controller containing all records, so you can create bindings to object controllers from there.

The filtering here is done through a simple String#indexOf. If you want to use a SC.Query instead, please do not forget to destroy the old record array before setting a new one to the content of the controller for the filtered records. SC.Store keeps a list of RecordArrays, and has no way of knowing when they are no longer useful. If you simply set the content to a new RecordArray without destroying the old one first, the Store will keep the old one forever, resulting in a memory leak.
So, if you are using queries, do not forget to do the following before setting the content.

```
  var c = this.get('content');
  if (c) c.destroy(); // destroy the old one to avoid a memory leak
  this.set('content', ret);
```

While the code below is perhaps not entirely optimal (because of a few extra bindings which perhaps are not necessarily), it will work.

The code for the views
``` 
  searchField: SC.TextFieldView.design({
    layout: { top: 25, height: 25, left: 10, width: 200 },
    hint: 'Search...',
    applyImmediately: true,
    isPassword: false,
    isTextArea: false,
    valueBinding: 'MyApp.myFullListController.search'
  }),

  filteredList: SC.ScrollView.design({
    layout: { left: 10, width: 310, top: 65, height: 150 },
    contentView: SC.ListView.design({
      contentValueKey: 'name',
      contentBinding: 'MyApp.mySearchListController.arrangedObjects',
      selectionBinding: 'MyApp.myFullListController.selection',
      selectionDelegate: MyApp.myFullListController,
      showAlternatingRows: true
      //allowsMultipleSelection: false
    })
  }),

```

The code for the controllers

```
MyApp.mySearchListController = SC.ArrayController.create({
  allRecordsBinding: SC.Binding.oneWay('MyApp.myFullListController.arrangedObjects'),

  orderBy: 'lastname',

  searchBinding: SC.Binding.oneWay('Eindexamen.studentListController.search'),

  searchHasChanged: function () {
    var s = this.get('search');
    var allRecords = this.get('allRecords');
    if (!s) {
      this.set('content', allRecords);
    }
    else {
      var ret = [];
      var name, obj;
      var ret = allRecords.filter(function (r) {
        var n = r.get('name');
        return n.indexOf(s) > -1;
      });
      this.set('content', ret);
    }
  }.observes('search')
});

MyApp.myFullListController = SC.ArrayController.create(SC.CollectionViewDelegate, {
  search: null,
  collectionViewSelectionForProposedSelection: function (view, sel) {
    // send to statechart and return current selection
    MyApp.statechart.sendEvent("changeSelection", sel);
    return this.get('selection');
  }
});
```