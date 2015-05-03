# $ajax

$ajax is a function for loading json and other data asynchronously and then working with that data when it has been loaded and is ready

**Example**

```JavaScript
// use ajax to load some json data asynchronously
$ajax('test.json', function( JSONdata ){

   // when the json data is available add it to the element
   $loco("#my-element").replaceHTML( JSONdata );

});
```