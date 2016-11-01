### Set the row object 

If you have before created rows, you can pass with two different way.


Option 1 - Static way

```
Vue.use(plekan,{
 ....
 rows: rows
 ....
 })

```

Option 2 - Dynamic way

```
<plekan :rows="rows"></plekan>
```

See [Dynamic props](https://vuejs.org/guide/components.html#Dynamic-Props)

Then, you can watch every changes via [event](Events).


####Custom components 

Via Vue template

**newComponent.vue**

```
 <template>
  <div class="plekan-template" v-html="_content" contenteditable="true"></div>
</template>

<script>
  import {mixinComponent} from 'plekan'

  var DEFAULT_CONTENT = `<section class="plekan-module-1">
        <div class="plekan-xs-12 plekan-sm-12 plekan-md-12 plekan-lg-12">
          <div class="p-text-center">
            <h2>I LOVE <small>plekan</small></h2>
            <hr>
          </div>
          <h1 class="p-text-center">Did you like it?</h1>
        </div>
      </section>`

  export default {
    mixins:[ mixinComponent ],
    data () {
      return {
        DEFAULT_CONTENT : DEFAULT_CONTENT
      }
    },
    /**
     * *
     * This method contains a magic variable
     */
    updated(){
     this.me.contents[this.displayLanguage]
       .fields["src"] = this.$el.querySelector('img').src
    }
  }
</script>
```

You need to `plekanComponentMixin` for write custom component. This mixin handles  - when update component html, which language is preview e.g. instead of yourself.

**Updated** method is a helpfull for extra fields of row.

If you have a any idea about **me**, **displayLanguage** ? Check [Concept](Concept) 


####Via HTML template


```
<script  type="text/x-template" id="customComponentTempate">
     <div class="custom-component" v-html="_content"></div>
</script>
....

var newComponent = Vue.component('componentName',{
    mixins:[plekan.plekanComponentMixin],
    data:function () {
        return {
            DEFAULT_CONTENT : '<div contenteditable="true" >Hi I'am the most beatiful component</div>'
        }   
    },
    template :'#customComponentTempate'
})

```


You can set of the component info like this

```
var customComponents = [
    {
        info : {
            "name"          : "componentName",
            "group"         : "custom",
            "thumbnail"     : "https://vuejs.org/images/logo.png"
        },
        component : newComponent / 
    }
]

```

Then you can pass plekan this components 

```
import {plekan} from 'plekan'

Vue.use(plekan.plekan,{ //or  plekan
  .....
  customComponents:customComponents,
  ....
})
```


Checkout example on code 
- [Custom component as vue template](https://github.com/abdullah/plekan/blob/master/src/core/modules/plekanmodule1.vue)
- [Custom component as HTML template](https://github.com/abdullah/plekan/blob/master/docs/index.html#L39)


___


Now , you can create special buttons , before see [Options](Options)

This buttons will show under the plekan content area . 
You can access and change your buttons on run time.

```
....
  plekan_buttons : { // Special buttons 
    save : {
      text : "Save",
      class:"plekan-footer-button cancel",
      callback : function (e) {
        // do this
      }
    },
    cancel : {
      text : "Cancel",
      class:"plekan-footer-button save",
      callback : function (e) {
        // do this
      }
    }
  }
....
```
