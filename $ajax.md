# $ajax

$ajax is a function for loading json and other data asynchronously and then working with that data when it has been loaded and is ready

**Example**

```JavaScript
// load some ajax
$ajax('test.json', function( JSONdata ){

   // load the json data into the element
   $loco("#my-element").addHTML( JSONdata );

});
```