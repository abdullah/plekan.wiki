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

```
   <template>
    <div class="plekan" v-html="content"></div>
   </template>

   <script>
     import {mixinComponent} from 'plekan'

     var DEFAULT_CONTENT = `
     <div class="plekan-clearfix">
       <h2 contenteditable="true" class="twocloumn-title">Title</h2>
         <div contenteditable="true" class="twocloumn-text">
           <p>Lorem ipsum dolor sit amet</p>
         </div>
         <div class="plekan-row">
           <div class="plekan-xs-6">
             <img src="http://scitechdaily.com/images/Universe-Collide_01.jpg" />
           </div>
           <div class="plekan-xs-6" contenteditable="true">
             <p>
               Lorem ipsum dolor sit amet, consectetur adipisicing elit, s
             </p>
           </div>
         </div>
     </div>
     `
     export default {
       mixins:[ mixinComponent ],
       data () {
         return {
           DEFAULT_CONTENT : DEFAULT_CONTENT
         }
       },
       updated(){
         this.me.contents[this.displayLanguage]
           .fields["src"] = this.$el.querySelector('img').src
       }
     }
   </script>
```

You need to `plekanComponentMixin` for write custom component. This mixin handles  - when update component html, which language is preview e.g. instead of yourself.

**Updated** method is a helpfull for extra fields of row.

If you have a any problem about **me**, **displayLanguage** ? Check [Concept](Concept) 





