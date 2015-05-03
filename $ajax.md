# $ajax

**Example**

```JavaScript
// load some ajax
$ajax('test.json', function( JSONdata ){

   // load the json data into the element
   $loco("#my-element").addHTML( JSONdata );

});
```