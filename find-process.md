The final step before serialisation in the [[Data Flow]] is `process`, which allows you to edit the objects returned from the Database Query before they are passed to the serializer. You can also manually filter or add extra data to the objects in real time if required. 

## Process implementation 

```
module.exports.autoroute = autorouteJson({
  model: Project,
  find: {
    process: function(results) {
       // do your magic here

       // return a promise that resolves to the processed results
    }
  },
});
```

The reason you need to return a promise from this process function is so that you can do any number of HTTP requests or database lookups with the results before they are passed to the serializer.