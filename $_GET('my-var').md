# $_GET('my-var')

$_GET('my-var') is an object with the name value pairs that are in the URL of the current document that is being viewed

**Example**

```JavaScript
switch($_GET('page'){
   case 'home':
      // show the home page
      break;
   case 'about':
      // show the about page
      break;
   default:
      // show the home page
}
```