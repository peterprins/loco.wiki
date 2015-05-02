# $ready

$ready is a function that lets you know all the document content has loaded and it is ready for your code to access it's elements

**Example**

```JavaScript
// if ready
if($ready(function(){

    // set font
    $loco('#my-element').addStyle('font-family: sans-serif;');

}));
```