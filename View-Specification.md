This document specifies the requirements for different elements in the View.

The overall design for the view consists of:
 * An index HTML file which sits at the root, defines global CSS values and variables inherited by custom elements, and simply contains the app element as the body of the page.
 * An app element which contains the main logic and actual HTML code. It contains the 4 main views, the input element, the validator element, and the model construction element. This element handles subpage transitions and state.
 * An input element which has a text input field and a "go" button which initiates the conversion of the hexadecimal input to the model. Fires an "amp-go-pressed" event when the user clicks "go"
 * A validator element which executes the validation functions defined under src/js/validation/. It updates as the user types and has properties saying whether or not the input is valid.
 * A model constructor element which uses the model construction functions defined under src/js/model/. It has properties for ingesting the hexadecimal entered by the user and outputting the resulting model. It will fire an "amp-error" event which can be listened to by the view to enter the error state. It will also fire an "amp-model-complete" event when the translation is complete.
 * The four inner "pages" or states
   * The "instructions" page. This page includes simple instructions on how to operate the webpage as well as providing helpful tips directing the user to the buttons in the top bar. This is the default page.
   * The "processing" page. This page has a spinning wheel which spins while the model constructor builds the model from the hexadecimal. The processing page has an attribute which tells the spinner to spin when the page is actually being displayed.
   * The "error" page. This page is displayed after the model constructor fires an "amp-error" event. It will display the hexadecimal input and highlight the good portion and the bad portion of the hex based on the error's nibblesConsumed property. It will also display the error message.
   * The "translation" page. Once the model constructor is done constructing the model, the translation page will receive the model from it and construct nested model representations.

# index.html

This file only contains global CSS rules and the \<amp-translation-page\> element. The CSS rules are defined as follows:
 * font-family - the default font for the page
 * background-color - background color of the page
 * Custom properties
   * --primary-color - The main color of the title bar and important elements of the webpage
   * --light-primary-color - The main color of the page, just lighter for accents and pops of color.
   * --dark-primary-color - Darker tone of the primary color, used for contrast with the primary color (see the input in [my sample site](http://emanguy.github.io/PolymerElements))
   * --accent-color - The color used for accenting interactable elements of the page. This is automatically used by things such as \<paper-button\> and \<paper-fab\>.
   * --light-accent-color and --dark-accent-color - same purpose as light and dark primary colors but with the secondary color.
   * --primary-text-color and --secondary-text-color - The primary text color is the default text color which should appear on bright backgrounds (which occurs most often). The secondary text color is for use on other colors such as a dark color in the title bar.

# App element (\<amp-translation-app\>)

>An app element which contains the main logic and actual HTML code. It contains the 4 main views, the input element, the validator element, and the model construction element. This element handles subpage transitions and state.

The app element is built on the [\<app-header-layout\>](https://elements.polymer-project.org/elements/app-layout?active=app-header-layout) element. These properties help the operation of the app itself:

 * state (string) - the state which the main page is in. This property is data-bound to the \<iron-pages\> element so different pages can be shown. By default it should make the \<amp-instruction-page\> visible
 * error (object) - the most recently thrown error by the \<amp-model-construct\> element. This is data bound into a property of the \<amp-error-page\> element
 * inputInvalid (boolean) - if this is true, the view should not initiate model construction
 * processing (computed) - Returns "true" when state matches the processing state.

These listeners also help:
 * amp-error - Caught when the model constructor detects an error. Causes the state to switch to the error page. When this is caught, the error page's inputHex property should be updated with the current hex input value.
 * amp-model-complete - Caught when the model constructor is finished processing. Causes the state to switch to the translation page.
 * amp-go-pressed - Fired from the input element when the go button is pressed. Initiates a function on \<amp-model-construct\> which begins the model construction process as long as inputInvalid is false.

# Input element (\<amp-hex-input\>)

>An input element which has a text input field and a "go" button which initiates the conversion of the hexadecimal input to the model. Fires an "amp-go-pressed" event when the user clicks "go"

The input element is a white box that floats centered under the title bar. To the right of the input is the "go" button which causes the element to fire its "amp-go-pressed" event. The element is built using \<paper-material\> and the [iron-flex-layout mixins](https://elements.polymer-project.org/guides/flex-layout#using-layout-mixins). You can use the mixins to define the element as being a horizontal layout so the elements are all in a line. The element uses \<iron-input\> for input and validation. The `validate()` function of \<iron-input\> should be called using [debounce](https://www.polymer-project.org/1.0/docs/devguide/instance-methods#async-and-debounce) so as to not bog down the input element with validation calls.

These properties affect the element:
 * raw-input (string) - A property which contains the raw input gathered from the input box.
 * invalid (boolean) - This property appears when the associated validator implementing IronValidatorBehavior states that the input in the box is invalid. This is mirrored from the enclosed \<iron-input\>.
 * validator (string) - Specifies the name of the validator to use for instantaneous validation as the user types.

# Validator (\<amp-validate\>)

>A validator element which executes the validation functions defined under src/js/validation/. It updates as the user types and has properties saying whether or not the input is valid.

The validator element doesn't have any physical HTML but it performs a critical role in checking the input at face value. The validator implements `validate(input)` for [IronValidatorBehavior](https://elements.polymer-project.org/elements/iron-validator-behavior). When the element is attached to the DOM it instantiates the validator and it can then be used by name by the input element.

# Model Constructor (\<amp-construct-model\>)

>A model constructor element which uses the model construction functions defined under src/js/model/. It has properties for ingesting the hexadecimal entered by the user and outputting the resulting model. It will fire an "amp-error" event which can be listened to by the view to enter the error state. It will also fire an "amp-model-complete" event when the translation is complete.

The `AMPParse.buildMessageGroup()` function should be called [asynchronously](https://www.polymer-project.org/1.0/docs/devguide/instance-methods#async-and-debounce) when an external source calls the `buildModel()` function. Calling asynchronously will ensure Polymer's event pipeline won't be clogged by the construction of the model.

This element has the following properties:

 * hexInput (string) - the raw string from the input. When calling the `AMPParse.buildMessageGroup()` function, the element should attempt to trim the "0x" on the front if it exists.
 * model (object) - the object built using the javascript builders.

Upon catching an error during parsing, the element should fire an "amp-error" event with the caught error attached. The error can then be retrieved through the event's **detail** property.

In addition, an amp-model-complete event should fire once the construction is done.

```javascript
try
{
  AMPParse.buildMessageGroup(new AMPHexConsumer(this.hexInput));
  
  ...

  this.fire("amp-model-complete");
}
catch (err)
{
  this.fire("amp-error", { attachedError: err });
}
```

# Instructions page (\<amp-instruction-page\>)

>The "instructions" page. This page includes simple instructions on how to operate the webpage as well as providing helpful tips directing the user to the buttons in the top bar. This is the default page.

This page really has no functionality besides showing general instructions on how to work the program.

# Processing page (\<amp-loading-page\>)

>The "processing" page. This page has a spinning wheel which spins while the model constructor builds the model from the hexadecimal. The processing page has an attribute which tells the spinner to spin when the page is actually being displayed.

This page contains a [\<paper-spinner\>](https://elements.polymer-project.org/elements/paper-spinner) which only spins when its one property is "true".

Property:
 * spinning (boolean) - true when the spinner should spin. This can be bound from the app element's **processing** property.

# Error page (\<amp-error-page\>)

>The "error" page. This page is displayed after the model constructor fires an "amp-error" event. It will display the hexadecimal input and highlight the good portion and the bad portion of the hex based on the error's nibblesConsumed property. It will also display the error message.

Properties:
 * error (obj) - The error object thrown from \<amp-construct-model\>. You can access the message at `error.message` and the number of consumed nibbles (fancy that, one nibble is one hex character) with `error.nibblesConsumed`.
 * inputHex (string) - a copy of the input hexadecimal being processed in the last model construction step

# Translation page (\<amp-translation-page>\)

>The "translation" page. Once the model constructor is done constructing the model, the translation page will receive the model from it and construct nested model representations.

The translation page has one property:

 * model (object) - the model from which to construct the translation

On the initial version of the translation page, we will just throw the raw model into a \<pre\> element with `JSON.stringify()`. 

If we have time we should develop custom elements for displaying every type definable by the model constructor. There are a few general guidelines to follow for these elements:
 1. To show nesting, give the custom element a black border with a width of 1px and give it a 16px margin on the left.
 2. Display properties of the element as an unordered list (bullet points)
 3. The table element should actually be displayed as an HTML table inside the black border.
 4. Subelements (i.e. those surrounded by the 1px black border) should never appear in the unordered list. The ordered list should appear first and then be followed by the subelements. **Elements which contain subelements can easily create many subelements using polymer's [dom-repeat](https://www.polymer-project.org/1.0/docs/devguide/templates#dom-repeat) helper element.**
 5. Elements which can contain any element should use the wrapper element described below
 6. Elements should really only have one property - "model".

## Wrapper element (\<amp-datatype-standin\>)

The wrapper element is to be included in types which enclose all other types such as the data collection and table. It should include the "model" property, then based on the type property of the model it should stamp a single custom element into its local DOM which can represent the model provided.