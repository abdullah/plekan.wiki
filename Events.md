###Catch event

List of events , Check for more [Options](Options)


```

plekanEvent: {
    onAdd : () => {},
    onDelete : () => {},
    onSort : () => {},
    onDuplicate : () => {},
    onUpdate : () => {},
    onInit : () => {},
    onFileUpload(){}
}

```

Events are catch two different way ;

**As global Vue instance**

```
this.$plekanEvent.onAdd = (row,index) => { // do this} 
```

**As on** ```Vue.use```

```
Vue.use(plekan.editor,{
  ...
  plekanEvent: {
    onAdd : () => {},
  }
  ...     
})

```
