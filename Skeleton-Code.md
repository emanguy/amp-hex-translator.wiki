# Skeleton Code

Here's a list of all the different sample code that you can use to build up elements and model construction stuff.

## Unit test
```HTML
<html>
<head>
  <meta charset="utf-8">

  <script src="/RELATIVE/PATH/TO/BOWER_COMPONENTS/webcomponentsjs/webcomponents-lite.js"></script>
  <script src="/RELATIVE/PATH/TO/BOWER_COMPONENTS/web-component-tester/browser.js"></script>
 
  <!-- Import your element here! -->
  <link rel="import" href="/RELATIVE/PATH/TO/YOUR/ELEMENT/your-element.html">
</head>

<body>
  <test-fixture id="NAME-OF-YOUR-ELEMENT-IDENTIFIER">
    <template>
      <your-element></your-element>
    </template>
  </test-fixture>

  <script>
suite("my-element's test suite title", function() {
  test("the name of my first test", function() {
    // Get access to the element inside the test fixture
    var myElement = fixture('NAME-OF-YOUR-ELEMENT-IDENTIFIER');
    
    // Do things with the element
    myElement.doAThing();

    // Mostly just try use ChaiJS assertions, link to the documentation below
    expect("this string").to.be.a.("string").and.equal("this string");
    });

  // More tests here...
});
  </script>
</body>
</html>
```

ChaiJS Assertion Library documentation: <http://www.chaijs.com>

Once you add a unit test to either your element or JavaScript code, just be sure to add it to the testSuites array in test/index.html at the root of the project.

If you want to do a JavaScript unit test, define it as a .js file, then basically just write everything enclosed in the script tag in the above example.

## Polymer element definition

```html
<!-- HTML Imports (YOU ALWAYS NEED TO INCLUDE POLYMER.HTML) -->
<link rel="import" href="/RELATIVE/PATH/TO/BOWER_COMPONENTS/polymer/polymer.html">

<!-- Import more elements here if need be -->

<dom-module id="my-element">
  <template>
    <style>
      /* CSS styles go here... */
    </style>

    <p>Here is my HTML with a data binding. The binding is {{mybinding}}</p>
  </template>

  <script>
Polymer({
  is: "my-element",

  properties: {
    mybinding: {
      type: Number,
      readOnly: true, // This is an optional attribute and should only be used if you don't want anyone modifying this attribute from outside the element.
      value: 7 // This is the default value. It is also optional.
    },
    notReadonly: {
      type: Number,
      value: 10
    }
  }

  functionForElement: function() {
    // Set a normal property
    this.notReadonly = 15;

    // Set a read only property
    this._setMybinding(30);
  }
});
</dom-module>
```

You can see more about how to define custom elements here: <https://www.polymer-project.org/1.0/docs/devguide/feature-overview>

You can browse the element catalog here: <https://elements.polymer-project.org>

## JavaScript function to be called asynchronously

The JavaScript functions we define will be in their own .js files.

```javascript
// Make sure the namespace is initialized
var AMPParse = AMPParse || {};

// Attach your JavaScript function to the global namespace. Other HTML files can just call AMPParse.myFunction()
AMPParse.myFunction = function() {
  // Code here...
}
```

You'll manage dependencies by importing javascript files in dependency order in your HTML:

```html
...
<head>
  <title>Some webpage</title>

  <script src="some-amp-js-file.js"></script>
  <script src="depends-on-some-amp-js-file.js"></script>
</head>
...
```
