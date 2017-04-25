# AMPHexConsumer

AMPHexConsumer is the JavaScript object we now use to manage trailing hexadecimal. It has one function and several properties that are useful for consuming the hexadecimal. Keep in mind that this does not track consumed nibbles so it deprecates the need for the trailingHex property but not the nibblesConsumed property of a builder's output.

**To use this object, you must first include AMPSetup.js in a script tag before your function's script tag**

## Constructing AMPHexConsumer

Constructing AMPHexConsumer is really simple. Just provide the constructor the hex you need to parse. You shouldn't need to worry about this except in your unit tests.

```javascript
var consumer = new AMPHexConsumer("ABCDEF");
```

## The consumeNibbles() function

The consumeNibbles() function causes the consumer to (by default) consume 2 nibbles off the front of the hexadecimal. It returns those nibbles as a string. If you need to consume more than 2 nibbles, fill in the optional parameter for the number of nibbles you need to consume.

**If you provide an odd number to this function or if you ask to consume more nibbles than are available, it will throw a RangeError.**

```javascript
// Consume two nibbles
var consumer = new AMPHexConsumer("ABCDEF");
var consumedNibbles = consumer.consumeNibbles(); // Returns "AB"

// Consume 6 nibbles
consumedNibbles = consumer.consumeNibbles(4); // Returns "CDEF" after the previous call
```

## Useful Properties

The AMPHexConsumer object has several properties that are **very** useful while parsing. These are:

 * **hexadecimal** -- the unconsumed hexadecimal digits left in the input. PLEASE DO NOT MODIFY.
 * **consumedHex** -- the hexadecimal output of the last consumeNibbles() call
 * **consumedHexInt** -- the integer value of the consumedHex property
 * **remainingNibbles** -- how many nibbles are left in the input
 * **isEmpty** -- true if there are nibbles left in the input, false otherwise

```javascript
var consumer = new AMPHexConsumer("08ABCD");
consumer.consumeNibbles(); // Consume 2 nibbles

console.log(consumer.hexadecimal); // Outputs "ABCD"
console.log(consumer.consumedHex); // Outputs "08"
console.log(consumer.consumedHexInt); // Outputs 8
console.log(consumer.remainingNibbles); // Outputs 4
console.log(consumer.isEmpty); // Outputs false

consumer.consumeNibbles(4); // Consume 4 nibbles, the rest of the input

console.log(consumer.isEmpty); // Outputs true
```

# AMPParse.buildUndeclaredType

To avoid cyclic dependencies for collection types which can construct every other type of object, you can use `AMPParse.buildUndeclaredType`. It takes the hex consumer and a type enumeration, then returns the constructed model object for that type, or throws an error if it doesn't recognize the enumeration.

```javascript
var typeEnumeration = 9; // 9 is a byte as per the spec

var constructedByte = AMPParse.buildUndeclaredType(hexadecimal, typeEnumeration); // Providing "9" will make buildUndeclaredType use buildByte() to construct the next 2 nibbles of the hexadecimal
```

# AMPParse.typeTable

AMPParse.typeTable is an object which maps type enumerations to real type names.

```javascript
var byteType = AMPParse.typeTable[9]; // Returns "Byte"
```