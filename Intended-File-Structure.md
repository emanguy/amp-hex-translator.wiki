This is the way files should be structured for this project.

* [project root]
  * index.html (main page)
  * doc/ (Visiting this will show documentation for custom elements) **GH-PAGES BRANCH ONLY**
     * index.html **GH-PAGES BRANCH ONLY**
     * all-elements.html (HTML import statements telling the doc tool which ones to document)) **GH-PAGES BRANCH ONLY**
  * test/ (Contains unit testing code)
    * index.html (Starts all unit tests. Add your element's tests here.)
    * sauce-test.html (Simple unit test that verifies the unit testing system is working properly.)
  * src/ (source code directory)
    * elements/ (contains custom elements)
      * element1/ (All code for element1 definition)
        * test/ (Contains unit tests for your element if there are more than one, or can just be test.html)
        * demo/ (Contains demos and sample code for your element) **OPTIONAL**
        * element1.html (The definition for your element)
      * element2/
        * ...
      * element3/
        * ...
    * js/ (contains the javascript functions called [asynchronously](https://www.polymer-project.org/1.0/docs/devguide/instance-methods#async-and-debounce) by the custom elements) ~~**NOTE: define javascript stuff in an HTML document and then import those HTML documents with HTML imports to avoid re-downloading the same JS file multiple times. It also lets you document your JS with the normal documentation tool!**~~ **EDIT: looks like Firefox doesn't like moving global javascript objects through HTML imports. Just use a script tag.**
      * AMPSetup/ (contains AMPSetup.js which includes things like adding a **nibblesConsumed** property to every Error and likely the Map containing OID names)
      * validation/ (contains javascript functions called by the AMPParse.validateInput())
      * model/ (contains javascript functions called by AMPParse.buildModel())
      * lib/ (contains javascript libraries which cannot be installed through bower)
  