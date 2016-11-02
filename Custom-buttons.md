###Custom editor buttons

Some case you want to  add specail buttons.

```javascript

Vue.use(plekan,{
.....
  customEditorButtons:[
    {
      type : 'stable',
      class : 'fa fa-code',
      callback (target,exec,selo,sel) {
        // open modal or change any then 
        execCommand('bold',null)
      }
    }
  ]
  ....
})

```

Properties and means

- **type :**  'stable' (left slide buttons group) or 'dynamic' 
- **class :** buttons css class
- **value :** exec command value 

```javascript
target : <DOM-TARGET>,
execCommand : (cmd,value)
selection : selo object reference to window.selection , // see more  [selo](https://github.com/abdullah/selo)
savedSelection : Selection text node

```

>Note : You must use the `execCommand` function for exec because we are handle it any operation before exec, see more detail on  [code](https://github.com/abdullah/plekan/blob/master/src/helper/index.js#L51)